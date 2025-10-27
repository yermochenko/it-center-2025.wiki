# Практическое задание №2. Работа с JUnit

Создать новый Maven-проект в своём GitHub-репозитории из 1-го практического задания. Добавить в него зависимость от библиотеки [«JUnit»](https://mvnrepository.com/artifact/org.junit.jupiter/junit-jupiter-api) (см. теорию в разделе [Использование библиотеки JUnit](JUnit)). Пример включения этой зависимости см. в проекте [`2-junit-example`](../tree/main/2-junit-example), в файле [`pom.xml`](../blob/main/2-junit-example/pom.xml) (строки с 18-ой по 26-ую).

Скопировать в проект классы из проекта [`2-junit-example`](../tree/main/2-junit-example):
* [`Main`](../blob/main/2-junit-example/src/main/java/Main.java)
* [`MainTest`](../blob/main/2-junit-example/src/test/java/MainTest.java)

Запустить модульные тесты. Изучить историю изменения метода `toRoman()` класса `Main`.

Скопировать в свой проект классы из проекта [`2-junit-example`](../tree/main/2-junit-example):
* [`RomanDigitParser`](../blob/main/2-junit-example/src/main/java/RomanDigitParser.java)
* [`RomanDigitParserTest`](../blob/main/2-junit-example/src/test/java/RomanDigitParserTest.java)

Запустить модульные тесты из класса `RomanDigitParserTest` и убедиться, что все они не выполняются.

Написать свою реализацию метода `parse()` класса `RomanDigitParser` так, чтобы он проходил все модульные тесты из класса `RomanDigitParserTest`.

Сделать commit & push внесённых в проект изменений.