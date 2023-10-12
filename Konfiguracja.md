## Konfiguracja

**Proszę o konfigurowanie nowych urządzeń wg. poniższych przykładów:**


1) Ustawienia w XML dla provisioning:
```
      <tv_protocols default="browser">

         <protocol type="browser" server="https//4box.naszawizja.org/dlx/" api="tvip" noui="true" />

      </tv_protocols>
```

2) Ustawienia w Hibox: link 


3) Konfiguracja dekodera (manualna):
```
Menu -> TV -> Ustawienia portalu internetowego:

Adres Portalu URL: https://4box.naszawizja.org/dlx/

Użyj portalu internetowego: Cały system

Menedżer portalu: Wyłączone

Tryb Interfejsu API: TVIP
```
# 
**Przykład konfiguracji dla TVIP (DHCP oraz PROVISIONING):**
```

############################## OPTIONS FOR TVIP ###############

###############################################################


option tvip_provision_server code 231 = text;

option tvip_update_server code 224 = text;


############################## CLASS TVIP ################################

##########################################################################

class "TVIP" {

    match if (option vendor-class-identifier="TVIPSTB");

    option tvip_provision_server "http://IP_SERWERA_GDZIE_BEDA_XMLE";

    option tvip_update_server "http://IP_SERWERA_GDZIE_BEDZIE_NASZ_SERWER_Z_SOFTAMI";

}
```


I teraz w przypadku dekodera:

```
host DEKODER{

            hardware ethernet [MAC];

            fixed-address [IP];

            option routers [BRAMA];

            option ntp-servers [NTP];

            option domain-name-servers [DNS];

            option tvip_provision_server "[SCIEZKA_DO_PLIKU_XML]";


}
```

Opis:


mac, ip, brama, ntp, dns: w/g specyfikacji sieci operatora

ścieżka do pliku xml: zgodna z umiejscowieniem na serwerze


Są dwie opcje podawania xml'a (dla wszystkich dekoderów jeden plik, lub wiele plików dla każdego dekodera z osobna)


Jeżeli chcecie mieć jeden xml prowizujący dla wszystkich dekoderów to wystarczy stworzyć jeden plik tvip_provision.xml

Jeżeli chcecie mieć dla każdego dekodera różny to można tworzyć foldery tak jak poniżej:


Folder np dekodery później żeby odróżniać folder z xmlem danego dekodera folder w postaci macka dekodera zamiast : podajemy np _. następnie folder "prov" (on jest konieczny bo dekoder z automatu szuka takiego folderu) i w tym folderze umieszczamy plik plik "tvip_provision.xml".



Przykładowa konfiguracja dla jednego pliku:


Dodajemy do serwera dhcp options, następnie dodajemy class, dodajemy wpis dla dekodera w option tvip_provision_server podajemy np. http://IP_SERWER/4box/


Czyli:

option tvip_provision_server "http://xxx.xxx.xxx.xxx/4box";


Pod wskazanym adresem w folderze 4box musi być folder prov a w nim plik tvip_provision.xml


rzeczywista ścieżka: http://xxx.xxx.xxx.xxx/4box/prov/tvip_provision.xml


W DHCP podajemy tylko ścieżkę do katalogu 4box, ponieważ dekoder sam z siebie szuka folderu prov i pliku tvip_provision.xml


I przykład takiego pliku może wyglądać tak:

```
<?xml version="1.0"?>

            <provision reload="10">

            <restart value="reboot" />

            <time tz="Europe/Warsaw" ntp="[SERWER_NTP]" />

        <tv_protocols default="browser">

        <protocol type="browser" server="https://4box.naszawizja.org/dlx/" api="tvip" noui="true" />

        </tv_protocols>

            </provision>
```
            

            

Później należy obserwować np apache2 czy dekoder odpytuje o plik xml

Pełny opis konfiguracji dostępny jest pod linkiem: https://wiki.tvip.ru/en/provisioning 