# Dnstwist
1, Dnstwist is a valuable tool for identifying potential phishing domains, typosquatting attempts, and other security risks. However, the generation of thousands of permutations, especially for longer input domains, can overwhelm analysts with irrelevant data. To enhance the efficiency and effectiveness of domain fuzzing, it is essential to focus on registered domains. one feature of dnstwist is to give as the typosquatting domain name that are registered. we use the command below to check registered domain only by using Dnstwist:-
   dnstwist --registered domain.name
let's try this feature by using one popular domain name :- Telegram.org
dnstwist --r telegram.org
i tried some from the out put i get and i will put the screenshoot of what i get:-

On the other hand, if only selected algorithms need to be used, --fuzzers argument is available, which takes a comma-separated list.
$ dnstwist --fuzzers "homoglyph,hyphenation" domain.name





Apart from the colorful terminal output, the tool allows exporting results to CSV and JSON:
## csv
dnstwist --format csv domain.name | column -t -s,
i tried this feature by using google.com
fuzzer         domain                 dns_a            dns_aaaa                   dns_mx                                  dns_ns
     
*original      google.com             64.233.180.100   2607:f8b0:4004:c21::64     smtp.google.com                         ns1.google.com

addition       google0.com            154.217.134.142                                                                     a.share-dns.com

addition       google1.com                                                                                                ns1.googledomains.com

addition       google2.com                                                                                                ns1.googledomains.com

addition       google3.com                                                                                                ns1.googledomains.com

addition       google4.com            185.53.177.54                               mail.h-email.net                        ns1.parkingcrew.net

addition       google5.com            93.191.168.52                                                                       ns1.markmonitor.com

addition       google6.com            95.211.219.65                                                                       ns1.hastydns.com

addition       google7.com                                                                                                ns1.googledomains.com

addition       google8.com                                                                                                ns1.googledomains.com

addition       google9.com            !ServFail        !ServFail                                                          !ServFail

addition       googlea.com            !ServFail        !ServFail                                                          !ServFail

addition       googleb.com            47.254.33.193                                                                       ns3.dns.com

addition       googlec.com            3.64.163.50                                                                         ns1.dan.com

addition       googled.com            !ServFail        !ServFail                                                          !ServFail

addition       googlee.com            142.251.37.196   2a00:1450:4006:812::2004                                           ns1.google.com

addition       googlef.com                                                                                                ns1.googledomains.com

addition       googleg.com            76.223.35.103                               mail.h-email.net                        ns1.dne.com

addition       googleh.com            109.234.111.119                                                                     ns1.ispapi.net

addition       googlei.com            82.192.82.227                                                                       ns1.kirklanddc.com

addition       googlej.com                                                                                                ns1.googledomains.com

addition       googlek.com            3.64.163.50                                                                         ns1.dan.com

addition       googlel.com                                                                                                ns1.googledomains.com

addition       googlem.com            107.161.23.204                                                                      ns1.dnsowl.com

addition       googlen.com            103.224.182.239                             park-mx.above.com                       ns1.abovedomains.com

addition       googleo.com                                                                                                ns1.googledomains.com

addition       googlep.com                                                                                                ns1.googledomains.com

addition       googleq.com                                                                                                ns1.parkingcrew.net

addition       googler.com                                                                                                ns1.googledomains.com

addition       googles.com            !ServFail        !ServFail                                                          !ServFail

addition       googlet.com            103.224.182.239                             park-mx.above.com                       ns1.abovedomains.com

addition       googleu.com            !ServFail        !ServFail                                                          !ServFail

addition       googlev.com                                                                                                ns1.googledomains.com

addition       googlew.com            107.161.23.204                                                                      ns1.dnsowl.com
## JSON
dnstwist -r --format json amazon.com | jq
[
  {
    "dns_a": [
      "205.251.242.103"
    ],

    "dns_mx": [
      "amazon-smtp.amazon.com"
    ],

    "dns_ns": [
      "ns1.amzndns.co.uk"
    ],

    "domain": "amazon.com",
    "fuzzer": "*original"
  },

  {
    "dns_a": [
      "3.33.139.32"
    ],

    "dns_ns": [
      "ns1.markmonitor.com"
    ],

    "domain": "amazon0.com",
    "fuzzer": "addition"
  },

  {
    "dns_a": [
      "15.197.245.13"
    ],

    "dns_ns": [
      "ns1.amzndns.co.uk"
    ],

    "domain": "amazon1.com",
    "fuzzer": "addition"
  },

  {
    "dns_a": [
      "15.197.245.13"
    ],

    "dns_ns": [
      "ns1.amzndns.co.uk"
    ],

    "domain": "amazon2.com",
    "fuzzer": "addition"
  },

  {
    "dns_a": [
      "3.33.139.32"
    ],

    "dns_ns": [
      "ns1.markmonitor.com"
    ],
    "domain": "amazon3.com",
    "fuzzer": "addition"
  },

 
The tool can perform real-time lookups to return geographical location (approximated to the country) of IPv4 addresses.

# # Phishing detection
The tool can fetch web pages and compare their fuzzy hashes to evaluate similarity
=> dnstwist  -s, --ssdeep  domain.name 




                        