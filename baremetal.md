# как написать свою ОС на Nim

* пример без некоторых необходимых компонентов: https://github.com/dom96/nimkernel
* опции компилятора подробно: https://nim-lang.org/docs/nimc.html

### сборка кросс-компилятора

В каталоге `~/nims/cross` находятся скрипты сборки минимального baremetal компилятора GNU gcc, с набором файлов для сборки под [[KVM]] и [[i486]] эмулируемых [[QEMU]].

```
$ cd ~/nims/cross
$ make dirs gcc
```