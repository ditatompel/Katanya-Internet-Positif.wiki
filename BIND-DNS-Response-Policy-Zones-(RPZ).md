BIND sejak versi 9.8 telah membawa fitur RPZ yang fungsi utamanya untuk memblokir akses ke zona yang dianggap vulgar atau memiliki tujuan ilegal.

## Contoh Konfigurasi named.conf
    options {
        # opsi konfigurasi sebelumnya
        response-policy {
            /* zone "kajian"; */
            zone "porn";
        };
    };
    /*
    zone "kajian" IN {
        type master;
        file "/lokasi/folder/zone/db_blacklist_kajian_named.conf";
    };
    */
    zone "porn" IN {
        type master;
        file "/lokasi/folder/zone/db_porn_named.conf";
    };