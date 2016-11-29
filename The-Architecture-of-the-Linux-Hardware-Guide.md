The server architecture is the following

                                                            ---------------------
                                                            |     Pricechart    |
                                                            |   192.168.3.116   |
                                  Internet <--------------->|                   |          
                                      |                     ---------------------
                                      |
                                 (CloudFlare)
                                      |
                              -----------------
                              | Reverse Proxy |
                              |     NGINX     |
                              -----------------
                                      ^
                                      |                                          lhg_scanner
                    ------------------|--------------------------------------------------------
                    |                 |                 |                                     |
                    |                 |                 |                                     |
                    v                 |                 v                                     v
    www.linux-hardware-guide.de       |      www.linux-hardware-guide.com           library.linux-hardware-guide.com
         -------------------          |          ---------------------                   ------------------
         |   Wordpress     |          |          |   Wordpress       |                   |  HWScans        |
         |   192.168.56.12 |          |          |   192.168.56.13   |                   |  192.168.56.15  |
         |   WP SQL DB     |          |          |   WP SQL DB       |                   |  upload server  |
         -------------------          |          ---------------------                   ------------------- 
                 ^                    |                     ^                                      |
                 |                    |                     |                                      |
                 |                    v                     |                                      |
                 |       sql.linux-hardware-guide.com       |                                      |
                 |          ---------------------           |                                      |
                 |          |     PriceDB       |           |                                      |
                 |          |                   |           |                                      |
                 ---------->|   192.168.56.14   |<-----------                scan results          |
                            | Transverse SQL DB |<--------------------------------------------------
                            ---------------------
                            

## Reverse Proxy
Forwards all request from the Internet to on of the main server (.com, .de, PriceDB, HWScans).
Traffic is partially cached

## Frontend Server
The two Wordpress server function as frontends to the German linux-hardware-guide.de and the international linux-hardware-guide.de server. Both servers use their own (independent) standard Wordpress SQL databases.

# HWScan Server
This server is used to gather and analyze all scan data. Scan results are fed-in by the lhg_scan script. Uploads are automatically analyzed and scan results are forwareded to the PriceDB server.

# PriceDB Server
 