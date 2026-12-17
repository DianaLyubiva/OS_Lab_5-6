# Lab_5_Report

### 1. У яких станах може перебувати процес у Linux?

Стан процесу відображається у стовпці `STAT` команди `ps aux` (вивід скорочено):

```
student@CsnKhai:~$ ps aux | head -20
USER       PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root         1  0.0  0.1   4204  2188 ?        Ss   11:25   0:01 /sbin/init
root         2  0.0  0.0      0     0 ?        S    11:25   0:00 [kthreadd]
root         3  0.2  0.0      0     0 ?        S    11:25   0:47 [ksoftirqd/0]
root         5  0.0  0.0      0     0 ?        S<   11:25   0:00 [kworker/0:0H]
root         6  0.0  0.0      0     0 ?        S    11:25   0:00 [kworker/u2:0]
root         7  0.0  0.0      0     0 ?        S    11:25   0:00 [rcu_sched]
root         8  0.0  0.0      0     0 ?        S    11:25   0:00 [rcu_bh]
root         9  0.0  0.0      0     0 ?        S    11:25   0:00 [migration/0]
root        10  0.0  0.0      0     0 ?        S    11:25   0:00 [watchdog/0]
...
```

Процес у Linux може перебувати в таких станах:
- `R` (Running) — виконується на процесорі або стоїть у черзі на виконання;
- `S` (Interruptible sleep) — очікує на подію (введення, таймер) і може бути перерваний сигналом;
- `D` (Uninterruptible sleep) — очікує на завершення операції введення-виведення (наприклад, з диском) і не реагує на сигнали;
- `T` (Stopped) — призупинений сигналом SIGSTOP або комбінацією Ctrl+Z;
- `Z` (Zombie) — завершився, але батьківський процес ще не зчитав його код завершення;
- `X` (Dead) — повністю завершений, у списку процесів практично не з'являється.

Основні переходи між станами: новий процес потрапляє в стан `R`; під час очікування переходить у `S` або `D` і повертається в `R`, коли подія відбулася; сигнал SIGSTOP переводить його в `T`, а SIGCONT — назад у `R`; після завершення процес стає `Z`, а потім зникає (`X`).

---

### 2. Вивчіть команду pstree. Виведіть (виділіть) ланцюжок (предків) поточного процесу.

Команда `pstree` відображає процеси у вигляді дерева, де видно зв'язок між батьківськими та дочірніми процесами. Корінь дерева — процес `init`, який запускається першим.

```
student@CsnKhai:~$ pstree
init─┬─cron
     ├─dbus-daemon
     ├─dhclient
     ├─5*[getty]
     ├─login───bash
     ├─rsyslogd───3*[{rsyslogd}]
     ├─sshd─┬─sshd───sshd─┬─bash───pstree
     │      │             └─bash───sleep
     │      └─sshd───sshd───sftp-server
     ├─systemd-logind
     ├─systemd-udevd
     ├─upstart-file-br
     ├─upstart-socket-
     └─upstart-udev-br
```

Запис `5*[getty]` означає п'ять однакових процесів, а `{rsyslogd}` у фігурних дужках — потоки процесу.

Щоб вивести лише ланцюжок предків поточної оболонки, використовується ключ `-s` (show parents) зі змінною `$$`, яка містить PID поточного bash. Ключ `-p` додає PID кожного процесу:

```
student@CsnKhai:~$ pstree -p -s $$
init(1)───sshd(716)───sshd(851)───sshd(871)───bash(892)───pstree(2792)
```

Ланцюжок показує, що поточна оболонка `bash` (PID 892) була запущена SSH-сервером `sshd` у відповідь на підключення з MobaXterm. Для виділення ланцюжка в повному дереві також можна використати ключ `-H PID`, який підсвічує вказаний процес і його предків.

---

### 3. Що таке файлова система proc?

`/proc` — це віртуальна файлова система, яка не зберігається на диску, а створюється ядром в оперативній пам'яті. Через її файли ядро надає інформацію про процеси та стан системи.

Кожному процесу відповідає каталог з назвою, що дорівнює його PID:

```
student@CsnKhai:~$ ls /proc | head -30
1
10
11
115
...
29
3
```

Крім каталогів процесів, у `/proc` є файли з інформацією про систему, наприклад версія ядра та час роботи системи (у секундах):

```
student@CsnKhai:~$ cat /proc/version
Linux version 3.13.0-63-generic (buildd@lgw01-14) (gcc version 4.8.2 (Ubuntu 4.8.2-19ubuntu1) ) #103-Ubuntu SMP Fri Aug 14 21:43:30 UTC 2015
student@CsnKhai:~$ cat /proc/uptime
23583.87 22999.22
```

---

### 4. Виведіть інформацію про процесор (його тип, підтримувані технології тощо).

Інформацію про процесор містить файл `/proc/cpuinfo`:

```
student@CsnKhai:~$ cat /proc/cpuinfo
processor       : 0
vendor_id       : GenuineIntel
cpu family      : 6
model           : 141
model name      : 11th Gen Intel(R) Core(TM) i7-11800H @ 2.30GHz
stepping        : 1
microcode       : 0xffffffff
cpu MHz         : 0.000
cache size      : 24576 KB
physical id     : 0
siblings        : 1
core id         : 0
cpu cores       : 1
...
flags           : fpu vme de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov pat pse36 clflush mmx fxsr sse sse2 ht nx rdtscp constant_tsc xtopology nonstop_tsc pni pclmulqdq ssse3 fma cx16 pcid sse4_1 sse4_2 movbe popcnt aes xsave avx f16c rdrand lahf_lm abm 3dnowprefetch arat fsgsbase bmi1 avx2 bmi2 invpcid rdseed adx
bogomips        : 8523.77
...
address sizes   : 39 bits physical, 48 bits virtual
```

- `model name` — модель процесора (Intel Core i7-11800H);
- `cache size` — розмір кешу;
- `cpu cores` — кількість ядер, доступних віртуальній машині (1);
- `flags` — підтримувані технології, наприклад `sse`–`sse4_2` і `avx`, `avx2` (набори векторних інструкцій), `aes` (апаратне шифрування AES), `pae` (розширення фізичних адрес), `nx` (захист від виконання коду в пам'яті даних).

Те саме в зручнішому вигляді виводить команда `lscpu`:

```
student@CsnKhai:~$ lscpu
Architecture:          i686
CPU op-mode(s):        32-bit
Byte Order:            Little Endian
CPU(s):                1
On-line CPU(s) list:   0
Thread(s) per core:    1
Core(s) per socket:    1
Socket(s):             1
Vendor ID:             GenuineIntel
CPU family:            6
Model:                 141
Stepping:              1
CPU MHz:               0.000
BogoMIPS:              8523.77
L1d cache:             48K
L1i cache:             32K
L2 cache:              1280K
L3 cache:              24576K
```

Віртуальна машина працює в 32-бітному режимі (`i686`) і має доступ до одного ядра процесора.

---

### 5. Використовуючи команду ps, отримайте інформацію про процес. Інформація має бути такою: власник процесу, аргументи, з якими процес було запущено, група-власник процесу тощо.

Для прикладу я взяла поточну оболонку bash, PID якої міститься у змінній `$$`:

```
student@CsnKhai:~$ echo $$
892
student@CsnKhai:~$ ps -fp $$
UID        PID  PPID  C STIME TTY          TIME CMD
student    892   871  0 11:40 pts/0    00:00:00 -bash
```

Ключ `-f` виводить повний формат, а `-p` задає PID процесу. Потрібні поля можна вибрати ключем `-o`:

```
student@CsnKhai:~$ ps -o user,group,pid,ppid,stat,ni,args -p $$
USER     GROUP      PID  PPID STAT  NI COMMAND
student  student    892   871 Ss     0 -bash
```

- `USER` — власник процесу (`student`);
- `GROUP` — група-власник (`student`);
- `PID` / `PPID` — ідентифікатор процесу та його батька (871 — це `sshd`);
- `STAT` — стан (`S` — очікування, `s` — лідер сесії);
- `NI` — пріоритет;
- `COMMAND` — команда з аргументами запуску (`-bash`, де дефіс означає login shell).

Більш детальну інформацію про процес можна отримати з файлу `/proc/PID/status`:

```
student@CsnKhai:~$ cat /proc/$$/status | head -15
Name:   bash
State:  S (sleeping)
Tgid:   892
Ngid:   0
Pid:    892
PPid:   871
TracerPid:      0
Uid:    1000    1000    1000    1000
Gid:    1000    1000    1000    1000
FDSize: 256
Groups: 4 24 27 30 46 109 110 1000
VmPeak:     6732 kB
VmSize:     6668 kB
VmLck:         0 kB
VmPin:         0 kB
```

---

### 6. Як визначити процеси ядра та користувацькі процеси?

Процеси ядра (kernel threads) створюються процесом `kthreadd` (PID 2) і мають такі ознаки:
- назва в квадратних дужках, наприклад `[kworker/0:1]`;
- PPID дорівнює 2;
- нульовий обсяг пам'яті (`VSZ` і `RSS` = 0), бо вони працюють у просторі ядра;
- немає керуючого терміналу (`?`).

```
student@CsnKhai:~$ ps -ef | head -25
UID        PID  PPID  C STIME TTY          TIME CMD
root         1     0  0 11:25 ?        00:00:01 /sbin/init
root         2     0  0 11:25 ?        00:00:00 [kthreadd]
root         3     2  0 11:25 ?        00:00:48 [ksoftirqd/0]
root         5     2  0 11:25 ?        00:00:00 [kworker/0:0H]
root         6     2  0 11:25 ?        00:00:00 [kworker/u2:0]
root         7     2  0 11:25 ?        00:00:00 [rcu_sched]
...
student@CsnKhai:~$ ps -o pid,ppid,cmd -p 2
  PID  PPID CMD
    2     0 [kthreadd]
```

Користувацькі процеси запускаються з виконуваних файлів, мають шлях або назву програми без квадратних дужок, займають пам'ять і часто прив'язані до терміналу:

```
student@CsnKhai:~$ ps -ef | grep student
student    835   795  0 11:27 tty1     00:00:00 -bash
root       851   716  0 11:39 ?        00:00:00 sshd: student [priv]
root       853   716  0 11:39 ?        00:00:00 sshd: student [priv]
student    871   851  0 11:39 ?        00:02:32 sshd: student@pts/0
student    888   853  0 11:39 ?        00:00:00 sshd: student@notty
student    889   888  0 11:39 ?        00:00:00 /usr/lib/openssh/sftp-server
student    892   871  0 11:40 pts/0    00:00:00 -bash
...
```

---

### 7. Виведіть на термінал перелік процесів. Коротко опишіть статуси процесів. У якому стані вони перебувають або можуть перебувати?

Повний перелік процесів виводить команда `ps aux` (вивід скорочено):

```
student@CsnKhai:~$ ps aux
USER       PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root         1  0.0  0.1   4204  2188 ?        Ss   11:25   0:01 /sbin/init
root         2  0.0  0.0      0     0 ?        S    11:25   0:00 [kthreadd]
...
root        27  0.0  0.0      0     0 ?        SN   11:25   0:00 [ksmd]
...
syslog     363  0.0  0.0  30476  1036 ?        Ssl  11:25   0:00 rsyslogd
...
root       694  0.0  0.0   4644   836 tty4     Ss+  11:25   0:00 /sbin/getty -8
...
student    871  0.6  0.1  11192  2112 ?        R    11:39   2:32 sshd: student@p
...
student    892  0.0  0.1   6668  3020 pts/0    Ss   11:40   0:00 -bash
student   4220  0.0  0.0   5216  1164 pts/0    R+   18:00   0:00 ps aux
```

Кількість процесів у кожному стані:

```
student@CsnKhai:~$ ps -eo stat | sort | uniq -c
      1 R+
     27 S
     18 S<
      3 S+
      2 SN
     13 Ss
      5 Ss+
      1 Ssl
      1 STAT
```

Більшість процесів перебуває у стані `S` (очікування), бо система майже не навантажена. У стані `R` лише сама команда `ps`. Додаткові символи після основного стану означають:
- `s` — лідер сесії (наприклад, оболонка bash);
- `+` — процес переднього плану в терміналі;
- `<` — високий пріоритет (процеси ядра з NI −20);
- `N` — низький пріоритет;
- `l` — багатопотоковий процес (`rsyslogd`).

---

### 8. Виведіть лише процеси конкретного користувача.

Ключ `-u` виводить процеси вказаного користувача:

```
student@CsnKhai:~$ ps -u student
  PID TTY          TIME CMD
  835 tty1     00:00:00 bash
  871 ?        00:02:32 sshd
  888 ?        00:00:00 sshd
  889 ?        00:00:00 sftp-server
  892 pts/0    00:00:00 bash
 3807 ?        00:00:09 bash
 4379 ?        00:00:00 sleep
 4380 pts/0    00:00:00 ps
```

Ключі `-U` та `-u` разом з `u` виводять процеси користувача в розширеному форматі:

```
student@CsnKhai:~$ ps -U student -u student u
USER       PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
student    835  0.0  0.1   6668  3008 tty1     S+   11:27   0:00 -bash
student    871  0.6  0.1  11192  2112 ?        S    11:39   2:32 sshd: student@p
student    888  0.0  0.0  11192  1908 ?        S    11:39   0:00 sshd: student@n
student    889  0.0  0.0   2460   812 ?        Ss   11:39   0:00 /usr/lib/openss
student    892  0.0  0.1   6668  3020 pts/0    Ss   11:40   0:00 -bash
student   3807  0.1  0.0   5772  1840 ?        Ss   16:27   0:09 bash -c while t
student   4422  0.0  0.0   4220   280 ?        S    18:01   0:00 sleep 1
student   4423  0.0  0.0   5216  1156 pts/0    R+   18:01   0:00 ps -U student -
```

Команда `pgrep` виводить лише PID і назви процесів:

```
student@CsnKhai:~$ pgrep -u student -l
835 bash
871 sshd
888 sshd
889 sftp-server
892 bash
3807 bash
4453 sleep
```

---

### 9. Які утиліти можна використовувати для аналізу задач, що виконуються (аналізуючи довідку команди ps)?

Для аналізу процесів використовуються такі утиліти:
- `ps` — знімок поточних процесів;
- `top` — перегляд процесів у реальному часі;
- `pstree` — дерево процесів;
- `pgrep` / `pidof` — пошук PID за назвою;
- `kill` / `pkill` — надсилання сигналів процесам;
- файлова система `/proc` — детальна інформація про кожен процес.

Приклади пошуку процесів SSH-сервера:

```
student@CsnKhai:~$ ps aux | grep sshd
root       716  0.0  0.1   7796  2488 ?        Ss   11:25   0:00 /usr/sbin/sshd -D
root       851  0.0  0.1  11192  3764 ?        Ss   11:39   0:00 sshd: student [priv]
root       853  0.0  0.1  11192  3752 ?        Ss   11:39   0:00 sshd: student [priv]
student    871  0.6  0.1  11192  2112 ?        S    11:39   2:32 sshd: student@pts/0
student    888  0.0  0.0  11192  1908 ?        S    11:39   0:00 sshd: student@notty
student   4582  0.0  0.0   4672   820 pts/0    R+   18:01   0:00 grep --color=auto sshd
student@CsnKhai:~$ pgrep -l sshd
716 sshd
851 sshd
853 sshd
871 sshd
888 sshd
student@CsnKhai:~$ pidof sshd
888 871 853 851 716
```

---

### 10. Яку інформацію виводить команда top?

Команда `top` показує процеси в реальному часі, оновлюючи дані кожні 3 секунди.

![top](top.png)

Верхня частина містить загальну інформацію про систему:
- рядок `top` — поточний час, час роботи системи, кількість користувачів та середнє навантаження за 1, 5 і 15 хвилин;
- `Tasks` — загальна кількість процесів і скільки з них виконуються, сплять, зупинені або є зомбі;
- `%Cpu(s)` — розподіл часу процесора: `us` (користувацькі процеси), `sy` (ядро), `ni` (процеси зі зміненим пріоритетом), `id` (простій), `wa` (очікування введення-виведення) тощо;
- `KiB Mem` / `KiB Swap` — використання оперативної пам'яті та файлу підкачки.

Стовпці таблиці процесів:
- `PID` — ідентифікатор процесу;
- `USER` — власник;
- `PR` / `NI` — пріоритет і значення nice;
- `VIRT` / `RES` / `SHR` — віртуальна, фізична та спільна пам'ять;
- `S` — стан процесу;
- `%CPU` / `%MEM` — частка процесора та пам'яті;
- `TIME+` — сумарний процесорний час;
- `COMMAND` — назва команди.

---

### 11. Виведіть процеси конкретного користувача за допомогою команди top.

Ключ `-u` залишає в `top` лише процеси вказаного користувача:

```
student@CsnKhai:~$ top -u student
```

![top -u student](top_user.png)

---

### 12. Які інтерактивні команди можна використовувати для керування командою top? Наведіть кілька прикладів.

Під час роботи `top` можна натискати клавіші для керування. Повний перелік виводить клавіша `h`:

```
Help for Interactive Commands - procps-ng version 3.3.9
Window 1:Def: Cumulative mode Off.  System: Delay 3.0 secs; Secure mode Off.

  Z,B,E,e   Global: 'Z' colors; 'B' bold; 'E'/'e' summary/task memory scale
  l,t,m     Toggle Summary: 'l' load avg; 't' task/cpu stats; 'm' memory info
  0,1,2,3,I Toggle: '0' zeros; '1/2/3' cpus or numa node views; 'I' Irix mode
  f,F,X     Fields: 'f'/'F' add/remove/order/sort; 'X' increase fixed-width

  L,&,<,> . Locate: 'L'/'&' find/again; Move sort column: '<'/'>' left/right
  R,H,V,J . Toggle: 'R' Sort; 'H' Threads; 'V' Forest view; 'J' Num justify
  c,i,S,j . Toggle: 'c' Cmd name/line; 'i' Idle; 'S' Time; 'j' Str justify
  x,y     . Toggle highlights: 'x' sort field; 'y' running tasks
  z,b     . Toggle: 'z' color/mono; 'b' bold/reverse (only if 'x' or 'y')
  u,U,o,O . Filter by: 'u'/'U' effective/any user; 'o'/'O' other criteria
  n,#,^O  . Set: 'n'/'#' max tasks displayed; Show: Ctrl+'O' other filter(s)
  C,...   . Toggle scroll coordinates msg for: up,down,left,right,home,end

  k,r       Manipulate tasks: 'k' kill; 'r' renice
  d or s    Set update interval
  W,Y       Write configuration file 'W'; Inspect other output 'Y'
  q         Quit
```

Клавіша `u` з введенням імені користувача фільтрує процеси так само, як ключ `-u`:

```
top - 18:08:07 up  6:42,  2 users,  load average: 0.00, 0.01, 0.05
Tasks:  68 total,   1 running,  67 sleeping,   0 stopped,   0 zombie
%Cpu(s):  1.0 us,  1.7 sy,  0.0 ni, 97.0 id,  0.0 wa,  0.0 hi,  0.3 si,  0.0 st
KiB Mem:   2064260 total,   161036 used,  1903224 free,    15364 buffers
KiB Swap:        0 total,        0 used,        0 free.   113256 cached Mem

  PID USER      PR  NI    VIRT    RES    SHR S %CPU %MEM     TIME+ COMMAND
  871 student   20   0   11192   2112   1248 S  0.7  0.1   2:35.32 sshd
 3807 student   20   0    5772   1840   1188 S  0.3  0.1   0:09.98 bash
  835 student   20   0    6668   3008   1644 S  0.0  0.1   0:00.04 bash
  888 student   20   0   11192   1908   1136 S  0.0  0.1   0:00.01 sshd
  889 student   20   0    2460    812    684 S  0.0  0.0   0:00.00 sftp-server
  892 student   20   0    6668   3020   1652 S  0.0  0.1   0:00.06 bash
 6429 student   20   0    5420   1412   1080 R  0.0  0.1   0:00.00 top
 6759 student   20   0    4220    280    228 S  0.0  0.0   0:00.00 sleep
```

Клавіша `1` показує завантаження кожного ядра окремо. Оскільки у віртуальної машини одне ядро, замість `%Cpu(s)` з'явився рядок `%Cpu0`:

![top, клавіша 1](top_cpu.png)

Клавіша `m` приховує рядки з інформацією про пам'ять:

![top, клавіша m](top_m.png)

Клавіша `t` приховує рядки зі статистикою задач і процесора:

![top, клавіша t](top_t.png)

Також клавіша `k` завершує процес за PID, `r` змінює пріоритет процесу (див. п. 15), `q` виходить із `top`.

---

### 13. Відсортуйте вміст вікна процесів за різними параметрами (наприклад, за обсягом використаного процесорного часу тощо).

За замовчуванням `top` сортує процеси за використанням процесора (`%CPU`), тому процеси з найбільшим навантаженням розташовані вгорі (див. скриншоти вище). Інші варіанти сортування задаються клавішами:
- `P` — за використанням процесора (`%CPU`);
- `M` — за використанням пам'яті (`%MEM`);
- `T` — за сумарним процесорним часом (`TIME+`);
- `N` — за PID;
- `R` — змінити порядок сортування на зворотний.

---

### 14. Поняття пріоритету, які команди використовуються для встановлення пріоритету?

Пріоритет визначає, скільки процесорного часу отримує процес порівняно з іншими. У Linux він задається значенням **nice** від −20 (найвищий пріоритет) до 19 (найнижчий), за замовчуванням 0. Звичайний користувач може лише знижувати пріоритет своїх процесів (збільшувати nice), а підвищення потребує прав root.

Команди для керування пріоритетом:
- `nice -n значення команда` — запустити процес із заданим пріоритетом;
- `renice -n значення -p PID` — змінити пріоритет запущеного процесу.

Для демонстрації я запустила у фоні два процеси `yes`, які постійно навантажують процесор: перший зі звичайним пріоритетом, другий зі значенням nice 10:

```
student@CsnKhai:~$ yes > /dev/null &
[1] 8007
student@CsnKhai:~$ nice -n 10 yes > /dev/null &
[2] 8044
student@CsnKhai:~$ ps -o pid,ni,pri,%cpu,cmd -C yes
  PID  NI PRI %CPU CMD
 8007   0  19 88.9 yes
 8044  10   9  9.0 yes
```

Процес зі звичайним пріоритетом (NI 0) отримує 88.9% процесорного часу, а процес зі зниженим пріоритетом (NI 10) лише 9%.

---

### 15. Чи можна змінити пріоритет процесу за допомогою команди top? Якщо так, то як?

Так. Для цього в `top` потрібно натиснути клавішу `r`, ввести PID процесу та нове значення nice. Я змінила пріоритет процесу 8044 з 10 на 19:

![renice у top](top_renice.png)

Після зміни процес 8044 з NI 19 отримує лише 3.2% процесора, тоді як процес 8007 з NI 0 займає 93.7%.

---

### 16. Вивчіть команду kill. Як за допомогою команди kill надіслати процесу керуючий сигнал? Наведіть приклади сигналів, що часто використовуються.

Команда `kill` надсилає процесу сигнал. Формат: `kill -сигнал PID` (сигнал можна вказати назвою або номером). Без ключа надсилається SIGTERM.

Часто використовувані сигнали:
- `1` SIGHUP — розрив зв'язку з терміналом, часто використовується для перезавантаження конфігурації;
- `2` SIGINT — переривання (Ctrl+C);
- `9` SIGKILL — негайне примусове завершення, не може бути перехоплений;
- `15` SIGTERM — коректне завершення (за замовчуванням);
- `18` SIGCONT — продовження роботи призупиненого процесу;
- `19` SIGSTOP — призупинення процесу;
- `20` SIGTSTP — призупинення з терміналу (Ctrl+Z).

Спочатку я завершила процеси `yes` з попередніх пунктів командою `pkill`, яка надсилає сигнал усім процесам із заданою назвою:

```
[1]-  Terminated              yes > /dev/null
[2]+  Terminated              nice -n 10 yes > /dev/null
```

Потім запустила тестовий процес `sleep`, призупинила його сигналом SIGSTOP, відновила сигналом SIGCONT і завершила сигналом SIGTERM:

```
student@CsnKhai:~$ sleep 1000 &
[1] 10213
student@CsnKhai:~$ kill -STOP 10213
student@CsnKhai:~$ ps -o pid,stat,cmd -p 10213
  PID STAT CMD
10213 T    sleep 1000

[1]+  Stopped                 sleep 1000
student@CsnKhai:~$ kill -CONT 10213
student@CsnKhai:~$ kill -15 10213
...
[1]   Terminated              sleep 1000
```

Після SIGSTOP процес перейшов у стан `T` (Stopped), а після SIGTERM завершився (`Terminated`).

---

### 17. Команди jobs, fg, bg, nohup. Для чого вони призначені? Використовуючи команди sleep, yes, продемонструйте механізм керування процесами за допомогою fg, bg.

- `jobs` — показує задачі (процеси), запущені з поточної оболонки, та їхні номери;
- `fg %N` — переводить задачу на передній план;
- `bg %N` — продовжує роботу призупиненої задачі у фоні;
- `nohup команда &` — запускає процес, який не завершиться після закриття терміналу (ігнорує сигнал SIGHUP);
- `&` у кінці команди запускає її одразу у фоні, а Ctrl+Z призупиняє процес переднього плану.

Я запустила `sleep 300` на передньому плані, призупинила його комбінацією Ctrl+Z і продовжила у фоні командою `bg`:

```
student@CsnKhai:~$ sleep 300
^Z
[2]+  Stopped                 sleep 300
student@CsnKhai:~$ jobs
[2]+  Stopped                 sleep 300
student@CsnKhai:~$ bg
[2]+ sleep 300 &
student@CsnKhai:~$ jobs
[2]+  Running                 sleep 300 &
```

Задача отримала номер 2, бо номер 1 на той момент займав процес `sleep 1000` з п. 16.

Потім я запустила у фоні `yes` і перевела `sleep` на передній план командою `fg`, після чого знову призупинила його:

```
student@CsnKhai:~$ yes > /dev/null &
[3] 11368
student@CsnKhai:~$ jobs
[2]-  Running                 sleep 300 &
[3]+  Running                 yes > /dev/null &
student@CsnKhai:~$ fg 2
sleep 300
^Z
[2]+  Stopped                 sleep 300
student@CsnKhai:~$ jobs
[2]+  Stopped                 sleep 300
[3]-  Running                 yes > /dev/null &
```

Задачі завершуються командою `kill` з номером задачі через `%`. Сигнал SIGTERM не завершує призупинений процес одразу, тому я використала SIGKILL:

```
student@CsnKhai:~$ kill -9 %2 %3
student@CsnKhai:~$ jobs
[2]+  Terminated              sleep 300
[3]   Killed                  yes > /dev/null
```

Наостанок я запустила процес через `nohup`, який продовжить роботу навіть після закриття терміналу:

```
student@CsnKhai:~$ nohup sleep 500 &
[4] 11699
student@CsnKhai:~$ jobs
[4]-  Running                 nohup sleep 500 &
```

---

### Висновки

У ході виконання першої частини лабораторної роботи я ознайомилася з поняттям процесу в Linux, його станами та ієрархією процесів. Я навчилася отримувати інформацію про процеси та систему за допомогою команд `ps`, `pstree`, `top`, `pgrep` і файлової системи `/proc`, а також відрізняти процеси ядра від користувацьких. На практиці я керувала пріоритетами процесів командами `nice` і `renice`, надсилала процесам сигнали командою `kill` та керувала фоновими задачами за допомогою `jobs`, `fg`, `bg` і `nohup`.
