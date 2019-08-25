## Nim: как начать?

* на основе https://howistart.org/posts/nim/1/ (с) written by Dennis Felsing 

Nim - это молодой и очень интересный императивный язык программирования, который постепенно приближается к релизу 1.0. Моя основная мотивация использования Nim - это сочетание продуктивности программиста и вычислительной производительности, а также радость программирования в человеческом синтаксисе (tribute to Lisp). В этом руководстве я собираюсь показать вам, как начать проект на Nim.

Для этого мы напишем небольшой интерпретатор для языка [brainfuck](https://ru.wikipedia.org/wiki/Brainfuck). В то время как Nim - практичный язык с кучей интересных фишек, Brainfuck наоборот совершенно не предназначен для программирования, хотя бы потому что весь его синтаксис это всего 8 односимвольных команд. Тем не менее, brainfuck отлично подходит для нас, поскольку его чрезвычайная простота позволяет легко написать для него интерпретатор. Позже мы даже напишем быстрый компилятор, который будет транслировать программы из brainfuck в Nim, чтобы показать что **Nim умеет выполнять части вашей программы даже во время её компиляции**. Мы поместим все это в nimble-пакет, и опубликуем его в глобальном хранилище пакетов.

### Установка

Самый простой способ: поставить готовый пакет из вашего дистрибутива:
```
$ sudo apt get install nim
```
Но поскольку язык пока очень нестабильный, и быстро изменяется, возможно вы захотите иметь свежую версию, поэтому можно последовать инструкции по установке с официального сайта.
```
$ curl https://nim-lang.org/choosenim/init.sh -sSf | sh
```

Двоичные файлы для Windows предоставляются в виде архива, который нужно распаковать в любое удобное место, и запустить `finish.exe`, который настроит систему. В других операционных системах вы можете запустить сценарий установки, указанный выше, прямо с сайта. Он определит версию вашей системы, скачает минимальный компилятор Nim, и перекомпилирует его из исходного кода. На современной системе это займет всего несколько минут, и при этом вы будете уверены что установилась актуальная версия.

Это подводит нас к первому интересному факту о Nim: он компилируется в первую очередь в C (также C++, Objective-C и даже JavaScript), а затем использует **любой оптимизирующий компилятор Си по вашему выбору** в качестве бэкенда для генерации машинного кода реальной программы. Вы получаете выгоду от зрелой экосистемы Си бесплатно, и при этом можете писать код под абсолютно любую платформу, или вообще [[написать свою ОС на Nim|baremetal]].

Nim устанавливается в ваш домашний каталог с правами пользователя, для дальнейшего использования нужно добавить в `~/.profile` и `~/.xsesstionrc` путь в переменную среды `PATH` и перелогиниться:
```shell
export PATH=$HOME/.nimble/bin:$PATH
```
Проверить успешность установки можно просмотрев версии двух основный программ: транслятора и менеджера пакетов:
```
ponyatov@debian:~$ nimble -v
nimble v0.10.2 compiled at 2019-08-24 18:09:47
git hash: d7c637c6bcd9a2f306d1126edb9d242f7e316db0

ponyatov@debian:~$ nim -v
Nim Compiler Version 0.20.2 [Linux: amd64]
Compiled at 2019-07-17
Copyright (c) 2006-2019 by Andreas Rumpf

git hash: 88a0edba4b1a3d535b54336fd589746add54e937
active boot switches: -d:release
```

### Создание проекта

Теперь мы готовы начать проект:
```sh
$ mkdir project ; cd project
```
Создайте в нем новый файл:
```nim
# hello.nim
echo "Hello World"
```
Мы компилируем код и запускаем его сначала двумя отдельными шагами:
```sh
$ nim c hello
$ ./hello
Hello World
```
Затем за один шаг, указав компилятору Nim с помощью опции запускать полученный двоичный файл сразу после его создания:
```sh
$ nim c -r hello
Hello World
```
Давайте заставим наш код сделать что-то немного более сложное, что может занять немного больше времени для запуска:
```nim
var x = 0
for i in 1 .. 100_000_000:
  inc x # увеличить x на единицу, это пример комментария

echo "Hello World ", x
```
Здесь мы инициализируем переменную `x` значением `0` и увеличиваем ее на единицу целых 100 миллионов раз. Попробуйте скомпилировать и запустить снова. Обратите внимание, сколько времени требуется для выполнения программы. Производительность Nimа настолько ужасная? Конечно нет, совсем наоборот! Сейчас мы только собираем двоичный файл в режиме полной отладки, добавляем проверки на целочисленные переполнения, выход за пределы массива и многое другое, и вообще не оптимизируем машинный код. Опция `-d:release` позволяет нам переключиться в режим релиза, что даcт нам полную скорость:
```sh
$ nim c hello
$ time ./hello
Hello World 100000000
real    0m1,263s
$ nim c -d:release hello
$ time ./hello
real    0m0,071s
```
Для сравнения полный аналог этой программы на Си:
```c
// hello_c.c
int x = 0;
int main() {
    for (int i = 1; i < 100000000; i++) x++;
    printf("Hello C");
}
```
```sh
$ gcc -O1 -ohello_c hello_c.c
$ time ./hello_c
Hello World
real    0m0,063s

$ gcc -O2 -ohello_c hello_c.c
$ time ./hello_c
Hello World
real    0m0,001s

```
Реально, на оптимизации `-O2` цикл просто был выкинут оптимизатором. Даже если бы разница по скорости была в 3-5 раз, это вполне приемлемая цена за язык с автоматическим управлением памятью, pythonic синтаксисом и полноценным [[метапрограммирование]]м (см. далее). На самом деле, если вам часто нужно решать вычислительные задачи, и скорость вычислений действительно критична, есть смысл посмотреть в сторону интеграции в Nim собственного специализированного компилятора, используя [[LLVM]].

#### менеджер пакетов `nimble`

Для создания нового проекта следует использовать пакетные менеджер `nimble`, который проинициализирует нужные файла конфигурации:
```sh
$ nimble init brainfuck
ponyatov@debian:~/nims/nim1$ nimble init brainfuck
      Info: Package initialisation requires info which could not be inferred.
        ... Default values are shown in square brackets, press
        ... enter to use them.
      Using "brainfuck" for new package name
      Using "Dmitry Ponyatov" for new package author
      Using "src" for new package source directory
    Prompt: Package type?
        ... Library - provides functionality for other packages.
        ... Binary  - produces an executable for the end-user.
        ... Hybrid  - combination of library and binary
        ... For more information see https://goo.gl/cm2RX5
     Select Cycle with 'Tab', 'Enter' when done
    Answer: binary
    Prompt: Initial version of package? [0.1.0]
    Answer: 0.0.1
    Prompt: Package description? [A new awesome nimble package]
    Answer: tutorial @ https://howistart.org/posts/nim/1/
    Prompt: Package License?
        ... This should ideally be a valid SPDX identifier. See https://spdx.org/licenses/.
     Select Cycle with 'Tab', 'Enter' when done
    Answer: MIT
    Prompt: Package Backend?
        ... c    - Compile using C backend.
        ... cpp  - Compile using C++ backend.
        ... objc - Compile using Objective-C backend.
        ... js   - Compile using JavaScript backend.
     Select Cycle with 'Tab', 'Enter' when done
   Choices:> c <
             cpp  
             objc  
             js  
    Prompt: Lowest supported Nim version? [0.20.2]
    Answer: 
   Success: Package brainfuck created successfully
```
* в последней версии Nim 0.20 появилась настройка проекта с меню, управляемым клавишей Tab

Во вновь созданном каталоге `brainfuck/` 
```
$ find brainfuck/
brainfuck/src/brainfuck.nim
brainfuck/brainfuck.nimble
```
файл конфигурации проекта `brainfuck.nimble` должен выглядеть так:
```
# Package

version       = "0.0.1"
author        = "Dennis Felsing"
description   = "tutorial @ https://howistart.org/posts/nim/1/"
license       = "MIT"
srcDir        = "src"
bin           = @["brainfuck"]

# Dependencies

requires "nim >= 0.20.2"
```
Добавим пакет `docopt` к проекту, который мы хотим создать, как это описано в [документации на создание nimble-пакета](https://github.com/nim-lang/nimble/#creating-packages). В настоящее время Nimble поддерживает установку пакетов из локального каталога, и репозиториев Git и Mercurial. Поддерживается глобальная база данных (репозиторий) публичных пакетов (библиотек) для Nim, но вы можете указать конкретный репозиторий и hash любой библиотеки с GitHub или любого другого сайта, если вам нужна какая-то частная или ваша собственная библиотека.

```sh
ponyatov@debian:~/nims/nim1$ nimble search docopt
     Error: Please run nimble refresh.
ponyatov@debian:~/nims/nim1$ nimble refresh
Downloading Official package list
    Success Package list downloaded.
ponyatov@debian:~/nims/nim1$ nimble search docopt
docopt:
  url:         https://github.com/docopt/docopt.nim (git)
  tags:        command-line, arguments, parsing, library
  description: Command-line args parser based on Usage message
  license:     MIT
  website:     https://github.com/docopt/docopt.nim
```
В оригинальном туториале библиотека `docopt` добавляется вручную, но правильнее использовать `nimble` из командной строки, чтобы он правильно добавил все зависимости, и скомпилировал связанные библиотеки:
```sh
$ nimble install docopt
Downloading https://github.com/docopt/docopt.nim using git
  Verifying dependencies for docopt@0.6.8
 Installing regex@>= 0.7.4
Downloading https://github.com/nitely/nim-regex using git
  Verifying dependencies for regex@0.12.0
 Installing unicodedb@>= 0.7.2
Downloading https://github.com/nitely/nim-unicodedb using git
  Verifying dependencies for unicodedb@0.7.2
 Installing unicodedb@0.7.2
   Success: unicodedb installed successfully.
 Installing unicodeplus@>= 0.5.0
Downloading https://github.com/nitely/nim-unicodeplus using git
  Verifying dependencies for unicodeplus@0.5.0
      Info: Dependency on unicodedb@>= 0.7 already satisfied
  Verifying dependencies for unicodedb@0.7.2
 Installing unicodeplus@0.5.0
   Success: unicodeplus installed successfully.
 Installing regex@0.12.0
   Success: regex installed successfully.
 Installing docopt@0.6.8
   Success: docopt installed successfully.
```

#### git

Мы хотим хранить ревизии нашего исходного кода и, возможно, в какой-то момент захотим опубликовать их в сети, так что давайте инициализируем репозиторий git:
```sh
~/brainfuck$ git init
$ git add brainfuck.nim brainfuck.nimble .gitignore
```
В `.gitignore` нужно прописать маски файлов, которые не включаются в контроль версий (временные файлы, результаты компиляции, логи и т.п.), в том числе и исполняемый файл, в который скомпилируется наша программа:
```
*~.
*.swp
*.log
nimcache/
brainfuck.exe
brainfuck
```

#### опции транслятора `nim.cfg` и `src/brainfuck.nim.cfg`

Мы включили каталог `nimcache/` в который транслятор Nim будет писать файлы сгенерированного кода для компилятора Си -- уточните, если вам интересно, как Nim компилируется через C. Изучение сгенерированных .c файлов полезно для понимания работы транслятора Nim, тем более что вы обязательно захотите воспользоваться множеством доступных C/C++ библиотек. В последнем релизе Nim создание каталога `nimcache/` в каталоге проекта стало по умолчанию отключено, поэтому для учебных целей добавьте в проект еще файл конфигурации компилятора:
```nim
# nim.cfg
--nimcache:nimcache
```

`nim.cfg` устанавливает опции компилятора целиком для проекта, но иногда нужно специально указывать опции для отдельных `.nim` файлов. Если вам понадобится это сделать, вы можете задавать индивидуальные опции в файлах `src/somefile.nim.cfg`:
```nim
# src/brainfuck.nim.cfg
gcc.options.always = "-O0 -g3"
```

#### сборка пакета

Начнем программу:
```nim
echo "Welcome to brainfuck"
```

Мы могли бы скомпилировать ее, как мы делали это раньше для `hello.nim`, но поскольку мы уже настроили наш пакет, давайте сделаем сборку через nimble:
```sh
$ nimble build
  Verifying dependencies for brainfuck@0.0.1
      Info: Dependency on docopt@>= 0.6.8 already satisfied
  Verifying dependencies for docopt@0.6.8
      Info: Dependency on regex@>= 0.7.4 already satisfied
  Verifying dependencies for regex@0.12.0
      Info: Dependency on unicodedb@>= 0.7.2 already satisfied
  Verifying dependencies for unicodedb@0.7.2
      Info: Dependency on unicodeplus@>= 0.5.0 already satisfied
  Verifying dependencies for unicodeplus@0.5.0
      Info: Dependency on unicodedb@>= 0.7 already satisfied
  Verifying dependencies for unicodedb@0.7.2
   Building brainfuck/brainfuck using c backend
```
```sh
$ ./brainfuck 
Welcome to brainfuck
```
Для установки бинарного файла в нашей системе можно использовать `nimble install`, чтобы мы могли запустить его из любого места:
```sh
$ nimble install
 Installing brainfuck@0.0.1
   Building brainfuck/brainfuck using c backend
   Success: brainfuck installed successfully.
```
По умолчанию собранные исполняемые файлы устанавливаются как расширение языковой системы Nim в ее bin-каталог:
```sh
$ which brainfuck
/home/ponyatov/.nimble/bin/brainfuck
```
Это отлично подходит для тех случаев, когда программа полностью работает, так как nimble build` фактически делает релизную сборку. Это занимает намного больше времени, чем отладочная сборка, и не учитывает проверки, которые так важны во время разработки, поэтому для разработки нам лучше подойдет `nim c -r brainfuck`. Не стесняйтесь выполнять нашу программу чаще по ходу разработки, чтобы почувствовать, как все работает.

## [[Пишем код]]

