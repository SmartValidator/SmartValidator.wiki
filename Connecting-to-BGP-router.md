 - BIRD - v2.0.0-pre1:
 - prerequisite libssh (Ubuntu: `apt-get install libssh-dev`)
```
   git clone -b v2.0.0-pre1 https://gitlab.labs.nic.cz/labs/bird.git
   autoconf
   ./configure
   make
```
   Example configuration snippet for making RTR connection to the validator:

```  
    roa4 table r4;
    roa6 table r6;

    protocol rpki {
        debug all;

        roa4 { table r4; };
        roa6 { table r6; };

        remote 127.0.0.1 port 8282;
    }

    filter peer_in {
        if roa_check(roa_table_name, net, bgp_path.last) = ROA_INVALID then {
            print "ROA check failed for ", net, " ASN ", bgp_path.last;
            reject;
        }
        accept;
    }

    protocol bgp my_peer {
        ipv4 { export all; };
        local as 64513;
        neighbor 192.168.1.1 as 64513;
        import filter peer_in;
    }
```

 - You should see the ROAs pushed from the validator to the router in the BIRD
   log. Example:
    ```
    ...
    bird: rpki1: Received IPv4 Prefix packet (41.84.133.0/24-24 AS19676)
    bird: rpki1 > added [best] 41.84.133.0/24-24 AS19676
    bird: rpki1: Received IPv4 Prefix packet (41.216.226.0/24-24 AS36941)
    bird: rpki1 > added [best] 41.216.226.0/24-24 AS36941
    bird: rpki1: Received IPv4 Prefix packet (169.239.208.0/22-24 AS327983)
    bird: rpki1 > added [best] 169.239.208.0/22-24 AS327983
    bird: rpki1: Received End of Data packet (session id: 48467, serial number: 1)
    ```