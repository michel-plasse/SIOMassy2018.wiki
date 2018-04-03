![](http://www.plantuml.com/plantuml/svg/TP1D2iCW48NtdYBhGXRztvNSevH1p1I4r1RdUQQIStYnYfJKADszUTzy8ZC8j4TuJEgwkNLzV-csv9wEuBL5d5cjnxon8y_t87_eFj7u3go-eNAg_aZQ67wX0GUQh8190-p0gfeRkSYPdSWwCTv2BIdtPnhZB5RIOkaqxFVXZD9rrW_bfX2MRc0tfdj-0000)

@startuml
[*] --> 1_non_traitée
1_non_traitée --> 2_refusée
1_non_traitée --> 3_reçue
3_reçue --> 2_refusée
3_reçue --> 5_acceptée
3_reçue --> 4_liste_attente
4_liste_attente --> 5_acceptée
5_acceptée --> 6_inscrit
6_inscrit --> 7_désisté
5_acceptée --> 7_désisté
2_refusée --> [*]
6_inscrit --> [*]
7_désisté --> [*]
@enduml