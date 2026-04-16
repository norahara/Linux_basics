* ## Part 1. OTni o’rnatish *

    - Grafiksiz interface o`rnatildi

    - cat  /etc/issue buyrug’ini bajarish orqali Ubuntu versiyasi aniqlandi.

       ![Versiya](./images/part1.png)
      
	


* ## Part 2. Foydalanuvchini yaratish *
    - 1-qator buyruqda yangi user yaratilgan
    - 2-qator buyruqda yangi user adm guruhiga qo`shildi
    - 3-qatorda esa parol o`rnatildi

      ![add user](./images/part2.png)
    ###  Har birining tekshirilgan natijalari 
    - 1 qator uchun 1;  2 – qator uchun 2;  3 – qator uchun 3;
    - cat /etc/passwd orqali tekshirildi

      ![result user](./images/part22.png)

      ![result user](./images/part23.png)
    - Yangi foydalanuvchi cat /etc/passwd buyrug’ini chiqishi


      ![result user](./images/part2last.png)

* ## Part 3. OT tarmog’i sozlamasi  *
    
    - Mashinaning nomini user-1 sifatida o'rnating.

       ![result part31](./images/part31.png)

    - Joriy joylashuvingizga mos vaqt mintaqasini o'rnating.

        ![result part31](./images/part32.png)

    - Konsol buyrug'i yordamida tarmoq interfeyslari nomlarini ko'rsating.

        ![result part31](./images/part34.png)

    - Konsol buyrug'idan foydalanib, DHCP serveridan ishlayotgan qurilmaning IP manzilini oling.

      ![result part31](./images/part35.png)

      > inet 10.0.2.15/24 brd 10.0.2.255 scope global dynamic enp0s3  ushbu qisim DHCP borligini isbotlaydi chunki 10.0.2.15 ipni avtomatik olyapti


    - Shlyuzning tashqi IP-manzilini (ip) va standart IP-manzil (gw) sifatida ham tanilgan shlyuzning ichki IP-manzilini aniqla va ko'rsat.

       ![result part31](./images/part351.png)

      > ip route buyrug`i orqali shlyuz ip manzili chiqarildi bunda default via 10.0.2.2 dev enp0s3 ... qismidan 10.0.2.2 asosiy (ichki) ip manzili

        
        ![result part31](./images/part361.png)

      > 217.30.173.218 shlyuzning tashqi ip manzili

    - Statik (DHCP serveridan olingan emas, qo’lda berilgan) ip, gw, dns sozlamalarini o’rnat (ommaviy DNS serverlaridan foydalan, masalan, 1.1.1.1 yoki 8.8.8.8).

      > Ubuntu da configuratsiya Netplan orqali amalga oshiriladi shu sababdan sudo nano /etc/netplan/01-netcfg.yaml
buyrug`i orqali netplanni ochib olammiz. 

      ![result part31](./images/part37.png)  

      > enp0s3 — bu qurilmaning interfeys nomi

    - Virtual mashinani qayta ishga tushir. Statik tarmoq sozlamalari (ip, gw, dns) oldingi punktda ko'rsatilganlarga mos kelishiga ishonch hosil qil.

       ![result part31](./images/part7.png)  
       
* ## Part 4. OTni yangilash *

  - Ishni bajarish vaqtida tizim paketlarini eng so'nggi versiyaga yangilang.

      ![result part31](./images/part41.png)  

      > Bu buyruq orqali tizim paketlari yangiliklari tekshirildi va endi quyidagi buyruq orqali yangilanadi:  sudo apt upgrade -y 


      ![result part31](./images/part42.png)  

  - Tizim paketlarini yangilagandan so'ng, agar siz yangilash buyrug'ini yana kiritsangiz, yangilanishlar yo'qligini ko'rsatadigan xabar paydo bo'lishi kerak.

      ![result part31](./images/part43.png)  

* ## Part 5. sudo buyrug’idan foydalanish *

  - Part 2-da yaratilgan foydalanuvchiga sudo buyrug'ini ishga tushirishga ruxsat bering.

      ![result part31](./images/part52.png)  

  - Hisobotda sudo buyrug'ining asl maqsadini tushuntiring (bu so'zning "sehrli" ekanligi haqida yozishning hojati yo'q).

     > sudo buyrug‘i – bu Superuser Do (ya’ni “superfoydalanuvchi nomidan bajaring”) degan iboraning qisqartmasidir. Bu buyruq orqali oddiy foydalanuvchi vaqtinchalik administrator huquqlari bilan tizimdagi muhim buyruqlarni bajarishi mumkin. Masalan, tizim sozlamalarini o‘zgartirish, paketlar o‘rnatish yoki boshqa foydalanuvchilarni boshqarish uchun sudo zarur. sudo xavfsizlikni ta’minlash uchun foydalanuvchi ruxsatsiz muhim operatsiyalarni bajara olmasligiga kafolat beradi.

  -  Part 2 punktida yaratilgan foydalanuvchi nomidan OT hostname-mini o'zgartiring (sudo yordamida). 

      ![result part31](./images/part53.png)  

* ## Part 6. Vaqt xizmatini o’rnatish va sozlash *

  - Vaqtni avtomatik sinxronlashtirish xizmatini sozlang.

     ![result part31](./images/part61.png)  

* ## Part 7. Matn muharrirlarini o'rnatish va ulardan foydalanish *

  - VIM matn muharrirlarini o’rnat (+ xohishga qarab har qanday ikkalasi NANO, MCEDIT, JOE va hokazo)

     ![result part31](./images/part71.png)  

  - Tanlangan uchta tahrirlovchining har biridan foydalanib, test_X.txt faylini yarating, bu erda X fayl yaratilgan muharrirning nomi. Unga taxallusingizni yozing, faylni yoping va o'zgarishlarni saqlang.

    > VIM muharriridan

     ![result part31](./images/part721.png)  
    
    > o`zgarishlarni saqlab qolgan holda chiqish uchun Esc so'ng :wq buyryg'i va Enter tugmasi bosiladi.

    > nano muhariridan

     ![result part31](./images/part73.png)  

    > o`zgarishlarni saqlab qolgan holda chiqish uchun ctrl + o so'ng ctrl + x tugmasi bosiladi va Enter tugmasi bosiladi.

    > joe muhariridan

     ![result part31](./images/part74.png)  

     > o`zgarishlarni saqlab qolgan holda chiqish uchun ctrl + k + x  tugmasi bosiladi bosiladi.

  - Tanlangan har uchta muharrirdan foydalanib, faylni tahrirlash uchun oching, faylni tahrirlang, nikneymni «21 School 21» qatoriga almashtiring, o'zgarishlarni saqlamasdan faylni yoping.

    > VIM muharriridan

     ![result part31](./images/part75.png)  
    
    > o`zgarishlarni saqlamasdan chiqish uchun Esc so'ng :q! buyryg'i va Enter tugmasi bosiladi.

    > nano muhariridan

     ![result part31](./images/part76.png)  

    > o`zgarishlarni saqlamasdan chiqish chiqish uchun ctrl + x so'ng n tugmasi bosiladi.

    > joe muhariridan

     ![result part31](./images/part77.png)  

    > o`zgarishlarni saqlamasdan chiqish chiqish uchun ctrl + c  so'ng y tugmasi bosiladi.
    
  - Tanlangan uchta muharrirning har biridan foydalanib, faylni qayta tahrirlang (oldingi punktga mos ravishda), keyin fayl (so'z) tarkibini qidirish va so'zni istalgan boshqasi bilan almashtirish funktsiyasini o'zlashtiring.

    > VIM muharriridan

     ![result part31](./images/part78.png)  
    
    > qidirish uchun Esk -> /norahara  almashtirish uchun esa Esk -> :%s/norahara/almashtirildi1/g

    > nano muharriridan

     ![result part31](./images/part79.png)  
    
    > qidirish uchun ctrl + w -> norahara  almashtirish uchun esa ctrl + \ -> norahara -> enter -> almashtirildi2

    > joe muharriridan

     ![result part31](./images/part710.png)  
    
    > qidirish uchun ctrl + k ->  f -> norahara  almashtirish uchun esa ctrl + k -> f norahara -> R -> almashtirildi 3

* ## Part 8. SSHD xizmatini o'rnatish va asosiy konfiguratsiyasi *

  - SSHd xizmatini o'rnat.

    ![result part31](./images/part8.png) 
  
  - Tizimni yuklashda xizmat avtostartini qo’sh.

    ![result part31](./images/part81.png) 

  - SSHd xizmatini port 2022 ga sozla.

    ![result part31](./images/part8l.png)

  - Ps buyrug’idan foydalanib, sshd jarayonining mavjudligini ko'rsating. Buning uchun jamoaga mos kalitlarni tanlashi kerak.

    ![result part31](./images/part83.png)

    > bu yerda ps - hozirda bo`layotgan jarayonlar ro'yxatini ko'rsatadi aux - barcha foydalanuvchilarni to'liq formatda | grep sshd esa sshd xizmatini filterlaydi
    
  - Tizimni qayta ishga tushir..


    > netstatni o`rnatish
      ![result part31](./images/part84.png)

    > netstat -tan buyrug’ini chiqarish
tcp 0 0 0.0.0.0:2022 0.0.0.0:* LISTEN
      ![result part31](./images/part86.png) 
    
    > t buyrug`i bu TCp pratakoli bo`yicha degani  a easa hammasi ya'ni "all" n esa ip ni number raqam ko`rinishida chaqiradi
    > IP 0.0.0.0 — bu barcha mavjud tarmoq interfeyslari degani (LAN, Wi-Fi, Loopback, ...)

      
* ## Part 9. top, htop utilitalarini o’rnatish va ishlatish *

  -   op, htop o’rnating va ishga tushiring.
top buyrug’ini chiqarish uchun hisobotda quyidagilarni aniqla va yoz:
      1. uptime,
      2. avtorizatsiyalangan foydalanuvchilar miqdori,
      3. tizimning o’rtacha yuklanishi,
      4. jarayonlarning umumiy soni,
      5. cpu -ni yuklash,
      6. xotirani yuklash,
      7. eng ko'p xotirani egallagan jarayonning pid-i,
      8. eng ko'p protsessor vaqtini oladigan jarayonning pid-i.
      
      ![result part31](./images/part92.png) 
  
      1. up 33 min
      2. user 1
      3. load averege 0...0
      4. tasks 158
      5. %cpu
      6. MIB mem 23111.6
      7. PID 1 : ![result part31](./images/part93.png) %MEM =0.1
      8. PID 1491 : ![result part31](./images/part94.png) %CPU =0.3

  - htop buyrug’ini chiqarish skrinshotini hisobotga qo’y:
      1. PID, PERCENT_CPU, PERCENT_MEM, TIME bo'yicha tartiblangan;

      ![result part31](./images/part96.png) 

      ![result part31](./images/part97.png) 

      ![result part31](./images/part98.png) 

      ![result part31](./images/part99.png) 
      
      2. sshd jarayoni uchun filtrlangan;

      ![result part31](./images/part910.png) 

      3. qidiruv yordamida topilgan syslog jarayoni bilan;
     
      ![result part31](./images/part911.png) 

      4. qo'shilgan hostname, soat va ish vaqti chiqishi bilan.
   
      ![result part31](./images/htop.png) 


* ## Part 10. fdisk Utilitasidan foydalanish *

  - fdisk -l buyrug’ini ishga tushiring.

      ![result part31](./images/part10.png) 
    > Hisobotda qattiq disk nomini, uning o'lchamini va sektorlar sonini, shuningdek almashtirish hajmini yozing.
      Qattiq disk nomi: /dev/sda  
Disk hajmi: 64 GiB  
Sektorlar soni: 125829120  
Almashtirish hajmi (swap): 6.5 gb
      ![result part31](./images/part101.png) 

* ## df Utilitasidan foydalanish *

  - df buyrug’ini ishga tushiring
Hisobotda ildiz bo'limi (/) uchun yozing:
    1. bo’lim hajmi, 29,751,268 KB ≈ 28.38 GiB
    2. band joy hajmi, 9,452,112 KB ≈ 9.01 GiB
    3. bo’sh joy hajmi, 18,762,544 KB ≈ 17.89 GiB
    4. foydalanish foizi 34 %
    5. Chiqishdagi o'lchov birligini aniqlang va hisobotga yozing.
      ![result part31](./images/part11.png) 
  - df - th bilan

    1. bo’lim hajmi, 29g
    2. band joy hajmi, 9.1G
    3. bo’sh joy hajmi, 18G
    4. foydalanish foizi 34 %
    5. Chiqishdagi o'lchov birligini aniqlang va hisobotga yozing.
      ![result part31](./images/part111.png) 

* ## Part 12. du utilitasidan foydalanish *

  - /home, /var, /var/log jildining o’lchamini chop eting (baytlarda, odam o’qiy oladigan shaklda).

      ![result part31](./images/part123.png) 
 
  - /var/log dagi barcha tarkibning o'lchamini chop eting (jami emas, balki har bir joylashtirilgan element uchun * dan foydalanib).
    
      ![result part31](./images/part121.png) 


* ## Part 13. ncdu utilitalarini o’rnatish va foydalanish *

  - /home, /var, /var/log papkalarining hajmini chiqar.
   
  ![result part31](./images/part123.png) 
 
  > /var/log uchun buyryq -> sudo ncdu /var/log

   ![result part31](./images/part130.png) 

  > /var uchun buyruq -> sudo ncdu /var

   ![result part31](./images/part131.png) 

  > /home uchun buyruq -> sudo ncdu /home
     
   ![result part31](./images/part132.png) 

* ## Part 14. Tizimli jurnallar bilan ishlash *

  -Ko’rish uchun oching:

    1. /var/log/dmesg
    2. /var/log/syslog
    3. /var/log/auth.log
    >Hisobotda oxirgi muvaffaqiyatli avtorizatsiya vaqtini, foydalanuvchi nomini va kirish usulini yozing.
      ![result part31](./images/part141.png) 
* ## Part 15. CRON rejalashtiruvchisidan foydalanish *
    >Ubuntu'da cron - bu vaqtga asoslangan ish rejalashtiruvchisi. Bu foydalanuvchilarga buyruqlar yoki skriptlarni kunlik, haftalik yoki oylik kabi ma'lum vaqt oralig'ida avtomatik ravishda ishga tushirishni rejalashtirish imkonini beradi. Ushbu rejalashtirilgan vazifalar cron vazifalari deb ataladi va ular crontab faylida aniqlanadi. Cron - bu tizimga texnik xizmat ko'rsatish, zaxiralash va boshqa takrorlanadigan vazifalarni avtomatlashtirish uchun asosiy vositadir.
  
  - Ish rejalashtiruvchisidan foydalanib, har 2 daqiqada ish vaqti buyrug'ini bajaring.
  
    ![result part31](./images/part152.png) 
   
    >CRON uchun joriy vazifalar ro'yxatini ko'rsatish.

      ![result part31](./images/part151.png) 

    >Ish rejalashtiruvchisidan barcha topshiriqlarni o’chirib tashlang.

      ![result part31](./images/part153.png) 
  




