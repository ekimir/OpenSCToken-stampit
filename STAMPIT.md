# Stampit Smart Card Suite 1.2.2

[Български](#български) | [English](#english)

## Български

**За кого е:** за хора, които имат квалифициран електронен подпис (КЕП) от StampIT на карта и искат да го използват на своя Mac. Не са нужни технически познания.

Това е независима разработка. StampIT, НАП и Агенцията по вписванията не са я правили и не отговарят за нея.

След инсталирането можете:

- да влизате с КЕП в държавни портали през Chrome, Safari и Firefox (Firefox още не е изпробван с новата карта на StampIT);
- да подписвате PDF документи в Adobe Acrobat;
- да подписвате в портала на Търговския регистър (и той още не е изпробван с новата карта);
- да подписвате заявления и приложени файлове в портала на Националната агенция за приходи (НАП), без да инсталирате Java.

### Какво ви трябва

- Mac с macOS 13 или по-нова версия. За да видите версията, отворете менюто с ябълката и изберете About This Mac.
- Карта с КЕП от StampIT и нейният ПИН. Не сме изпробвали пакета с карти от други доставчици.
- USB четец за смарт карти. macOS разпознава повечето четци. За модела Circle CIR-115 пакетът съдържа драйвер.
- Администраторската парола за вашия Mac.

### Инсталиране

1. Отворете [страницата на версията](https://github.com/ekimir/OpenSCToken-stampit/releases/tag/v1.2.2). В края на страницата, под Assets, щракнете върху `StampitSmartCard-1.2.2.pkg`. Останалите файлове не ви трябват.
2. Отворете изтегления файл с двойно щракване. macOS ще откаже да го отвори, защото Apple не е проверила пакета. Натиснете Done, а не Move to Trash.
3. Разрешете пакета:
   - При macOS 15 и по-нови версии отворете System Settings от менюто с ябълката, после Privacy & Security, и слезте до раздела Security. До името на пакета натиснете Open Anyway и потвърдете с паролата си.
   - При macOS 14 и по-стари версии задръжте Control, щракнете върху файла и изберете Open.
4. Следвайте указанията на инсталатора и въведете администраторската парола. macOS може да я поиска още веднъж или два пъти, защото трябва да започне да се доверява на два нови сертификата (вижте „Какво добавя пакетът на вашия Mac“). Ако накрая някоя част липсва, инсталаторът съобщава за грешка и отваря текстов файл. В него пише какво липсва и какво да направите. Ако видите грешка, но не се отвори файл, пуснете инсталатора още веднъж.
5. Извадете четеца и го включете отново заедно с картата. Без тази стъпка macOS може да не открие подписа.
6. macOS може да предложи да инсталира „command line developer tools“. Това е безплатен набор от програми на Apple, без който подписването в порталите на Търговския регистър и на НАП не работи. Натиснете Install и изчакайте около 10 минути.
7. Затворете напълно Chrome, Safari, Firefox и Acrobat с ⌘Q и ги отворете отново.

### Проверка

Натиснете ⌘ и интервал, напишете Terminal и натиснете Enter. В прозореца напишете `stampit-doctor` и отново натиснете Enter. Ако всички редове показват GREEN, Mac-ът вижда картата и подписа. Ако някой ред не е GREEN, извадете четеца, включете го отново с картата и повторете проверката.

Преди първия важен документ подпишете за проба един PDF в Acrobat, защото `stampit-doctor` не проверява самото подписване.

### Как се подписва

- **Влизане в портал:** изберете сертификата с вашето име и въведете ПИН.
- **Търговски регистър и НАП:** при всеки подпис се отваря прозорец, който иска ПИН. Ако Chrome попита дали порталът може да се свърже с вашата мрежа или с програми на компютъра, изберете Allow.
- **НАП:** порталът може да ви предложи файл, чието име завършва на `.jnlp`. Той е за програмата с Java и не ви трябва. Месечните справки-декларации по ДДС още не могат да се подписват с този пакет.
- **Acrobat:** когато подписвате с Digital ID, изберете сертификата с вашето име.

**Внимавайте с ПИН кода:** след три грешни опита картата се заключва. Пакетът не запазва ПИН.

### Ако нещо не работи

- Първо извадете четеца и го включете отново заедно с картата.
- **Порталът на НАП съобщи „Липсващо/Променено устройство“ след подаване.** Обновете страницата и въведете ПИН, ако macOS го поиска. Преди да подадете отново, проверете в „Подадени данни“ дали НАП вече е получила заявлението.
- **Докато сте в портал с картата,** не пускайте `stampit-doctor`: след него картата може да забрави ПИН и порталът да спре да отговаря.
- **`stampit-doctor` показа READER_FAULT.** Четецът е спрял да отговаря. Включете го в друг порт. Ако съобщението се повтаря, четецът е повреден.
- **Порталът отказва входа със сертификат, а macOS не иска ПИН.** Chrome може още да използва старата си връзка с картата. Запазете каквото попълвате в отворените страници, напишете `chrome://restart` в адресната лента на Chrome и натиснете Enter. Chrome се затваря, отваря отново същите страници и вие влизате в портала наново.
- **Acrobat не показва сертификата.** Затворете Acrobat с ⌘Q и го отворете отново.
- **Подписването в Търговския регистър или в НАП не започва.** В Terminal напишете `xcode-select --install`, натиснете Enter и потвърдете с Install. Така инсталирате програмите от стъпка 6, ако macOS не ги е предложила сама.
- Ако искате помощ, опишете проблема в [Issues](https://github.com/ekimir/OpenSCToken-stampit/issues) и добавете текста, който показва `stampit-doctor`. Всеки може да прочете написаното там, затова не пишете ПИН и лични данни.

### Какво сме изпробвали

Изпробвахме програмите от версия 1.2.2 поотделно, на един Mac с процесор на Apple и с новата карта на StampIT (Gemalto IDPrime 940).

| Какво | Резултат |
|---|---|
| Подпис на PDF в Acrobat | работи, октомври 2026 г. |
| Влизане в портала за електронно правосъдие с Chrome | работи, октомври 2026 г. |
| Подписване на заявление и приложени файлове в портала на НАП с Chrome | работи, 27 декември 2026 г. |
| Поправката на съобщението „Липсващо/Променено устройство“ | първият ѝ вариант работи в пробите с картата; крайният е преминал автоматичните тестове, но още не е изпробван в самия портал |
| Firefox и Търговският регистър с новата карта | още не са изпробвани |
| По-старата карта на StampIT | работи с версия 1.1.0, с тази още не е изпробвана |
| Инсталаторът | версия 1.2.1 се инсталира успешно на втори Mac, декември 2026 г.; версия 1.2.2 се инсталира със същите стъпки |
| Програмата за премахване | изпробвахме стъпките ѝ върху копие на папките, но още не сме я пускали на истински компютър |

### Какво добавя пакетът на вашия Mac

- `/Applications/Utilities/OpenSCTokenApp.app` дава на macOS достъп до картата.
- `/Library/OpenSC` съдържа OpenSC 0.27.1 и програмата, която следи дали подписът работи след обновяване на macOS.
- `/Library/StampIT` съдържа сертификатите на StampIT и програмата за подписване в порталите. Тя приема връзки само от вашия компютър.
- `/Library/LaunchAgents/org.stampit.biss-mimic.plist` пуска тази програма, когато влезете в профила си.
- `/Library/Preferences/org.mozilla.firefox.plist` съдържа настройките за Firefox.
- `/Library/LaunchDaemons/org.stampit.guard.boot.plist` и `/Library/LaunchAgents/org.stampit.guard.agent.plist` пускат проверката на подписа при включване на компютъра и на четеца.
- `/usr/local` съдържа драйвера за четеца CIR-115 и командите на OpenSC, `stampit-doctor` и `stampit-uninstall`.
- `/Applications/Utilities/OpenSC Notify.app` и файлът `opensc.module` в `/opt/homebrew/etc/pkcs11/modules` са част от OpenSC.

Инсталаторът добавя и три сертификата, които важат за целия Mac. На два от тях macOS започва да се доверява:

- **StampIT Global Root CA** е основният сертификат на StampIT. С него macOS може да провери, че вашият подпис е издаден от StampIT. Доверието обаче е по-широко: вашият Mac приема за истински всеки сертификат, който StampIT издаде, включително сертификат на уебсайт.
- **localhost** е сертификат, който инсталаторът създава на вашия Mac. С него браузърът се свързва с програмата за подписване на същия компютър. За други сайтове той не важи.

Третият, StampIT Global Qualified CA, свързва вашия подпис с основния сертификат на StampIT и не получава отделно доверие.

### Премахване

1. Отворете Terminal, напишете `sudo stampit-uninstall` и натиснете Enter. Въведете паролата за вашия Mac; докато я пишете, на екрана не се вижда нищо.
2. Програмата показва какво ще премахне. Напишете `yes` и натиснете Enter. macOS може да поиска паролата още веднъж или два пъти заради сертификатите.
3. Рестартирайте компютъра.

Подписът и ПИН на картата не се променят. Ако OpenSC, драйверът или сертификатите на StampIT са били на вашия Mac преди първото инсталиране, програмата ги оставя. Ако след това сте започнали да ползвате OpenSC и с друга карта, напишете `sudo stampit-uninstall --keep-opensc`. Ако сте инсталирали пакета върху версия 1.1.0 или 1.2.0, програмата не знае какво е имало преди нея и премахва всичко изброено. Firefox може да запази своите копия на сертификатите, докато не ги изтриете от настройките му.

## English

**Who this is for:** people who have a StampIT qualified electronic signature on a smart card and want to use it on their own Mac. You need no technical knowledge.

This is an independent project. StampIT, the National Revenue Agency and the Registry Agency did not make it and are not responsible for it.

After you install the package, you can:

- log in to Bulgarian government portals with your card in Chrome, Safari and Firefox (we have not tried Firefox with the new StampIT card yet);
- sign PDF documents in Adobe Acrobat;
- sign in the portal of the Commercial Register (also not tried with the new card yet);
- sign applications and attached files in the portal of the National Revenue Agency (NRA) without installing Java.

### What you need

- A Mac with macOS 13 or later. The Apple menu, About This Mac, shows your version.
- A StampIT card with a qualified electronic signature, and its PIN. We have not tried the package with cards from other providers.
- A USB smart-card reader. macOS recognises most readers. The package includes a driver for the Circle CIR-115 model.
- The administrator password of your Mac.

### Install

1. Open the [release page](https://github.com/ekimir/OpenSCToken-stampit/releases/tag/v1.2.2). At the end of the page, under Assets, click `StampitSmartCard-1.2.2.pkg`. You do not need the other files.
2. Double-click the downloaded file. macOS refuses to open it, because Apple has not checked this package. Click Done, not Move to Trash.
3. Allow the package:
   - On macOS 15 or later, open System Settings from the Apple menu, then Privacy & Security, and scroll to Security. Click Open Anyway next to the name of the package and confirm with your password.
   - On macOS 14 or earlier, hold Control, click the file and choose Open.
4. Follow the installer and enter the administrator password. macOS may ask for it once or twice more, because it has to start trusting two new certificates (see "What the package adds to your Mac"). If a part is missing at the end, the installer reports an error and opens a text file. The file says what is missing and what to do. If you see an error but no file opens, run the installer once more.
5. Unplug the reader and plug it in again with the card inside. Without this step, macOS may not find your signature.
6. macOS may offer to install the "command line developer tools". This is a free set of programs from Apple, and signing in the Commercial Register and NRA portals does not work without it. Click Install and wait about 10 minutes.
7. Quit Chrome, Safari, Firefox and Acrobat with ⌘Q and open them again.

### Check that it works

Press ⌘ and the space bar, type Terminal and press Enter. In the window, type `stampit-doctor` and press Enter again. If every line shows GREEN, your Mac sees the card and the signature. If a line is not GREEN, unplug the reader, plug it in again with the card and repeat the check.

Before your first important document, sign a test PDF in Acrobat, because `stampit-doctor` does not check signing itself.

### How to sign

- **Logging in to a portal:** choose the certificate with your name and enter your PIN.
- **Commercial Register and NRA:** a window asks for your PIN at every signature. If Chrome asks whether the portal may connect to your network or to programs on your computer, choose Allow.
- **NRA:** the portal may offer you a file whose name ends in `.jnlp`. It belongs to the Java program, and you do not need it. The package cannot sign monthly VAT returns yet.
- **Acrobat:** when you sign with a Digital ID, choose the certificate with your name.

**Be careful with your PIN:** the card locks after three wrong attempts. The package does not store the PIN.

### If something does not work

- First unplug the reader and plug it in again with the card inside.
- **The NRA portal says „Липсващо/Променено устройство“ (missing or changed device) after you submit.** Reload the page and enter your PIN if macOS asks for it. Before you submit again, look in „Подадени данни“ (submitted data) to see whether the NRA already has your application.
- **While you are logged in to a portal with the card,** do not run `stampit-doctor`: the card may forget your PIN afterwards, and the portal may stop responding.
- **`stampit-doctor` shows READER_FAULT.** The reader has stopped responding. Plug it into another port. If the message comes back, the reader is broken.
- **A portal refuses your certificate login, and macOS does not ask for your PIN.** Chrome may still be using its old connection to the card. Save what you are filling in on open pages, type `chrome://restart` in Chrome's address bar and press Enter. Chrome closes and opens the same pages again; then log in to the portal once more.
- **Acrobat does not show your certificate.** Quit Acrobat with ⌘Q and open it again.
- **Signing in the Commercial Register or the NRA does not start.** In Terminal, type `xcode-select --install`, press Enter and confirm with Install. This installs the programs from step 6 if macOS did not offer them.
- If you need help, describe the problem in [Issues](https://github.com/ekimir/OpenSCToken-stampit/issues) and add the text that `stampit-doctor` shows. Anyone can read what you write there, so leave out your PIN and personal data.

### What we have tried

We tried the programs of version 1.2.2 one by one, on one Mac with an Apple processor and with the new StampIT card (Gemalto IDPrime 940).

| What | Result |
|---|---|
| Signing a PDF in Acrobat | works, October 2026 |
| Logging in to the e-justice portal with Chrome | works, October 2026 |
| Signing an application and attached files in the NRA portal with Chrome | works, 27 December 2026 |
| The fix for the "missing or changed device" message | its first version works in tests with the card; the final one has passed the automated tests, but we have not tried it in the portal yet |
| Firefox and the Commercial Register with the new card | not tried yet |
| The older StampIT card | works with version 1.1.0, not tried with this one yet |
| The installer | version 1.2.1 installed successfully on a second Mac, December 2026; version 1.2.2 installs with the same steps |
| The uninstaller | we tried its steps on a copy of the folders, but have not run it on a real computer yet |

### What the package adds to your Mac

- `/Applications/Utilities/OpenSCTokenApp.app` gives macOS access to the card.
- `/Library/OpenSC` holds OpenSC 0.27.1 and the program that checks whether your signature still works after a macOS update.
- `/Library/StampIT` holds the StampIT certificates and the program that signs in the portals. It accepts connections only from your own computer.
- `/Library/LaunchAgents/org.stampit.biss-mimic.plist` starts that program when you log in.
- `/Library/Preferences/org.mozilla.firefox.plist` holds the settings for Firefox.
- `/Library/LaunchDaemons/org.stampit.guard.boot.plist` and `/Library/LaunchAgents/org.stampit.guard.agent.plist` start the check of the signature when the computer starts and when you plug in the reader.
- `/usr/local` holds the driver for the CIR-115 reader and the commands of OpenSC, `stampit-doctor` and `stampit-uninstall`.
- `/Applications/Utilities/OpenSC Notify.app` and the file `opensc.module` in `/opt/homebrew/etc/pkcs11/modules` are parts of OpenSC.

The installer also adds three certificates that apply to the whole Mac. macOS starts to trust two of them:

- **StampIT Global Root CA** is StampIT's main certificate. With it, macOS can check that StampIT issued your signature. The trust is wider than that, however: your Mac accepts every certificate that StampIT issues as genuine, including a certificate of a website.
- **localhost** is a certificate that the installer creates on your Mac. The browser uses it to connect to the signing program on the same computer. It is not valid for other sites.

The third one, StampIT Global Qualified CA, links your signature to StampIT's main certificate and gets no trust of its own.

### Remove the package

1. Open Terminal, type `sudo stampit-uninstall` and press Enter. Enter the password of your Mac; nothing appears on the screen while you type it.
2. The program shows what it will remove. Type `yes` and press Enter. macOS may ask for the password once or twice more because of the certificates.
3. Restart the computer.

The signature and the PIN on the card do not change. If OpenSC, the driver or the StampIT certificates were on your Mac before the first installation, the program leaves them. If you have since started to use OpenSC with another card, type `sudo stampit-uninstall --keep-opensc` instead. If you installed the package over version 1.1.0 or 1.2.0, the program does not know what was there before that version, and it removes everything listed. Firefox may keep its own copies of the certificates until you delete them in its settings.
