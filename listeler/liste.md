# Subnet.
## Nerede karşılaştım?
Bilgisayar Ağlarıyla boş zamanlarımda ilgilenirken, 3.katmanı (Network katmanında) derinden öğrenirken karşılaştım.   
## Ne öğrendim?
IP adresi, bir ağda cihazların birbirleriyle veri alışverişi yapması için gereken dijital kimliktir. Her cihazın, yerel ağda (LAN) kendisine özgü kimliği vardır. Subnet (Alt ağ) ise IP adresinin israfından kaçınmak ve güvenli trafik için kullanılan, bölünen ağlardır. 
## Örnek
```
Şirketimize telekom operatörü tarafından 192.168.1.0 ana IP bloğu verildiğini varsayalım. Şirketteki departmanları birbirinin ağ trafiğinden ayırmak ve güvenliği sağlamak için alt ağlara (subnet) bölüyoruz.

1. Alt Ağ (Subnet 1): Muhasebe Departmanı

• Subnet Maskesi: 255.255.255.128 ( /25 )
• Bu Subnet'in Amacı: Ağdaki ilk 126 IP adresini bu departmana ayırır.
• Cihazların IP Adresleri:
	• 192.168.1.1 → Muhasebe Müdürü'nün bilgisayarı
	• 192.168.1.2 → Muhasebe yazıcısı
	• 192.168.1.3 → Stajyerin bilgisayarı

2. Alt Ağ (Subnet 2): Yazılım Departmanı

• Subnet Maskesi: 255.255.255.128 ( /25 )
• Bu Subnet'in Amacı: Ağın geri kalan 126 IP adresini bu departmana ayırır.
• Cihazların IP Adresleri:
	• 192.168.1.129 → Kıdemli Yazılımcı'nın bilgisayarı
	• 192.168.1.130 → Test sunucusu
	• 192.168.1.131 → Kod depolama sunucusu

```
## Kaynak
[İTÜBİDB](https://bidb.itu.edu.tr/seyir-defteri/blog/2013/09/07/alt-aglara-bolme-subnetting)
