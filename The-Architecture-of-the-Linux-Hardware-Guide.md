
                                                            ---------------------
                                                            |     Pricechart    |
                                                            |   192.168.3.116   |
                                  Internet <--------------->|                   |          
                                      |              |      ---------------------
                                      |              |
                                 (CloudFlare)        ---------------- development server: 
                                      |                               192.168.3.112 (.de)  
                              -----------------                       192.168.3.113 (.com)
                              | Reverse Proxy |                       192.168.3.114 (PriceDB)
                              |     NGINX     |                       192.168.3.115 (HWScan) 
                              -----------------
                                      ^
                                      |
                                      |                                          lhg_scanner
                    ------------------|--------------------------------------------------------
                    |                 |                 |                                     |
                    |                 |                 |                                     |
                    v                 |                 v                                     v
    www.linux-hardware-guide.de       |      www.linux-hardware-guide.com           library.linux-hardware-guide.com
         -------------------          |          ---------------------                   ------------------
         |   Wordpress     |          |          |   Wordpress       |                   |  HWScan         |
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

## Wordpress Frontend Servers
The two Wordpress (WP) server function as frontends to the German linux-hardware-guide.de and the international linux-hardware-guide.de server. Both servers use their own (independent) standard Wordpress SQL databases.

## HWScan Server
This server is used to gather and analyze all scan data. Scan results are fed-in by the lhg_scan script. Uploads are automatically analyzed and scan results are forwarded to the PriceDB server.

## PriceDB Server
Acts as the main SQL server. It contains several tables, which are used by the Wordpress frontend servers simultaneously (detailed overview to be added). 
It stores 
* the information gathered from different hardware distributors (e.g. price and availability data from companies like Amazon).
* so-called "transverse" informations whenever data is useful for both WP servers (e.g. user stats).  
* Scan results: Analysis results from the hardware scans submitted to the HWScan server

Overview of the [PriceDB tables](../PriceDB-database-structure)

## Pricechart Server
The generation of up-to-date price charts is very CPU demanding due to the high amount of data to be processed. Therefore, the chart generation process was outsourced to an external server. Data is transferred to this external server on a regular basis and charts are generated continuously. Updated charts are transferred back to the frontend WP servers to be included in the web page. 