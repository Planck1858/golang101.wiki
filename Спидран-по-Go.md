_**Спидран по Go**_

# Содержание
1. [Короткий обзор языка](#1)
2. [Зарезервированные слова - ключевые слова и идентификаторы](#2)
3. [Обзор типов](#3)
4. [Строка](#4)
5. [Массив](#5)
6. [Слайс](#6)
7. [Ссылка, указатель](#7)
8. [Map (хеш-таблица)](#8)
9. [Сктруктура](#9)
10. [Функция, анонимная функция, метод](#10)
11. [Интерфейс](#11)
12. [Обработка ошибок](#12)
13. [Scope функций](#13)
14. [Defer](#14)
15. [Type Switch](#15)
16. [Горутина](#16)
17. [Канал](#17)
18. [Планировщик (scheduler)](#18)
19. [Сборшик мусора (GC)](#19)
20. [Понятия Data race, Race condition, Deadlocks, Livelocks, Starvation](#20)
21. [Память в Go](#21)
22. [Выравнивание и заполнение структур](#22)
23. [Языковая механика Escape Analysis](#23)
24. [Языковая механика Memory Profiling](#24)
25. [Стандратный набор инструментов](#25)

## Короткий обзор языка<a id='1'></a>
Язык **Go** был представлен в 2009 году в корпорации Google. Его полное название — Golang — производное от «Google language». Язык создали Роб Пайк и Кен Томпсон.

Цель проекта — создать современную альтернативу C и C++ и сделать разработку ПО в Google более быстрой.

Язык должен был решить такие проблемы, как:

* Медленная сборка программ
* Неконтролируемые зависимости
* Использование программистами различных подмножеств языка
* Трудности с пониманием программ — из-за сложного синтаксиса, плохого документирования
* Дублирование разработок
* Высокая стоимость обновлений
* Сложности разработки инструментария
* Плохое межъязыковое взаимодействие

В основе языка **Golang** — база лучших функций из языков C и C++, Python, Pascal, Oberon и Modula. Сначала Go использовали внутри Google, но затем он стал применяться в компаниях по всему миру: HP, Adobe, Microsoft, Facebook, BBC, Uber, Dropbox, Netflix, Яндекс, ВКонтакте, Avito, Ozon и других.

### Особенности языка
* Компилируемость
* Многопоточность
* Строгая статическая типизация
* Понятный и простой синтаксис
* Инструменты для разработчиков
* Наличие «сборщика мусора»
* Кроссплатформенность
* Полная поддержка Unicode
* Нехватка конструкций для ООП

### Класс языка:
Многопоточный, императивный, структурированный, частично объектно-ориентированный (https://go.dev/doc/faq#Is_Go_an_object-oriented_language , https://go.dev/talks/2012/chat.slide#5), компилируемый.

[многопоточный](https://ru.wikipedia.org/wiki/%D0%9F%D0%B0%D1%80%D0%B0%D0%BB%D0%BB%D0%B5%D0%BB%D1%8C%D0%BD%D1%8B%D0%B5_%D0%B2%D1%8B%D1%87%D0%B8%D1%81%D0%BB%D0%B8%D1%82%D0%B5%D0%BB%D1%8C%D0%BD%D1%8B%D0%B5_%D1%81%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D1%8B), [императивный](https://ru.wikipedia.org/wiki/%D0%98%D0%BC%D0%BF%D0%B5%D1%80%D0%B0%D1%82%D0%B8%D0%B2%D0%BD%D0%BE%D0%B5_%D0%BF%D1%80%D0%BE%D0%B3%D1%80%D0%B0%D0%BC%D0%BC%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5), [структурированный](https://ru.wikipedia.org/wiki/%D0%A1%D1%82%D1%80%D1%83%D0%BA%D1%82%D1%83%D1%80%D0%BD%D0%BE%D0%B5_%D0%BF%D1%80%D0%BE%D0%B3%D1%80%D0%B0%D0%BC%D0%BC%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5), [объектно-ориентированный](https://ru.wikipedia.org/wiki/%D0%9E%D0%B1%D1%8A%D0%B5%D0%BA%D1%82%D0%BD%D0%BE-%D0%BE%D1%80%D0%B8%D0%B5%D0%BD%D1%82%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%BD%D0%BE%D0%B5_%D0%BF%D1%80%D0%BE%D0%B3%D1%80%D0%B0%D0%BC%D0%BC%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5)[[1]](https://ru.wikipedia.org/wiki/Go#cite_note-1)[[2]](https://ru.wikipedia.org/wiki/Go#cite_note-2)
Тип исполнения	[компилируемый](https://ru.wikipedia.org/wiki/%D0%9A%D0%BE%D0%BC%D0%BF%D0%B8%D0%BB%D1%8F%D1%82%D0%BE%D1%80)

Официальный сайт с документацией и бинарниками - https://go.dev/

### Пример Ping-Pong программы на Go:
```go
package main

import (
	"fmt"
	"time"
)

func main() {
	var ping string
	ping = "ping"
	pong := "pong"

	pingCh := make(chan string, 0)
	pongCh := make(chan string, 0)

	go func() {
		for {
			fmt.Println(<-pingCh)
			time.Sleep(time.Second)
			pongCh <- pong

		}
	}()

	go func() {
		for {
			fmt.Println(<-pongCh)
			time.Sleep(time.Second)
			pingCh <- ping
		}
	}()

	pingCh <- ping

	time.Sleep(time.Second * 10)
}
```

## Зарезервированные слова - ключевые слова и идентификаторы<a id='2'></a>
Список идентификаторов
```
Для функций:
make, len, cap, new, append, copy, close, 
delete, complex, real, imag, panic, recover

Для констант:
true, false, iota, nil

Для типов:
int, int8, int16, int32, int64, uint,
uint8, uint16, uint32, uint64, uintptr,
float32, float64, complex128, complex64,
bool, byte, rune, string, error
```

Ключевые слова
```
break     default      func    interface  select
case      defer        go      map        struct
chan      else         goto    package    switch
const     fallthrough  if      range      type
continue  for          import  return     var
```

## Обзор типов<a id='3'></a>
## Строка<a id='4'></a>
## Массив<a id='5'></a>
## Слайс<a id='6'></a>
## Ссылка, указатель<a id='7'></a>
## Map (хеш-таблица)<a id='8'></a>
## Сктруктура<a id='9'></a>
## Функция, анонимная функция, метод<a id='10'></a>
## Интерфейс<a id='11'></a>
## Обработка ошибок<a id='12'></a>
## Scope функций<a id='13'></a>
## Defer<a id='14'></a>
## Type Switch<a id='15'></a>
## Горутина<a id='16'></a>
## Канал<a id='17'></a>
## Планировщик (scheduler)<a id='18'></a>
## Сборшик мусора (GC)<a id='19'></a>
## Понятия Data race, Race condition, Deadlocks, Livelocks, Starvation<a id='20'></a>
## Память в Go<a id='21'></a>
## Выравнивание и заполнение структур<a id='22'></a>
## Языковая механика Escape Analysis<a id='23'></a>
## Языковая механика Memory Profiling<a id='24'></a>
## Стандратный набор инструментов<a id='26'></a>
