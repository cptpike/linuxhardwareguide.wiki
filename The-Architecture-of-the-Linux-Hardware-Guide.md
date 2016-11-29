The server architecture is the following

                                                            ---------------------
                                                            |     Pricechart    |
                                                            |   192.168.3.116   |
                                  Internet <--------------->|                   |          
                                      |                     ---------------------
                                      |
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
