# Практическое задание №6. Итераторы

## Часть 1

Создайте класс `ZeroNumbersWithZeroDigitsRemover` с методом `remove(List<Integer>)`:

```java
package by.vsu;

import java.util.Iterator;
import java.util.List;

public class NumbersWithZeroDigitsRemover {
	public static void remove(List<Integer> list) {
        // TODO: реализовать обработку списка через итератор
	}
}
```

В методе этого класса с помощью итератора удалить все числа в десятичной записи которых есть хотя бы один ноль (за исключением ведущих нулей).

Проверить правильность работы метода с помощью следующего модульного теста:

```java
package by.vsu;

import org.junit.jupiter.api.Test;

import java.util.ArrayList;
import java.util.List;

import static org.junit.jupiter.api.Assertions.*;

class NumbersWithZeroDigitsRemoverTest {
	@Test
	void remove() {
		List<Integer> list = new ArrayList<>(List.of(102, 123, 890, 700, 456, 789));
		NumbersWithZeroDigitsRemover.remove(list);
		assertEquals(new ArrayList<>(List.of(123, 456, 789)), list);
	}
}
```

## Часть 2

Создайте класс `IntegerNumber` как обёртку над типом `int`:

```java
package by.vsu;

public class IntegerNumber {
	private final int value;

	public IntegerNumber(int value) {
		this.value = value;
	}

	public int getValue() {
		return value;
	}
}
```

Реализуйте в этом классе возможность через итератор перебирать цифры числа, хранящегося в объекте этого класса, так, чтобы следующий метод мог вывести в консоль все цифры числа:

```java
IntegerNumber number = new IntegerNumber(123);
for(int i : number) {
	System.out.println(i);
}
```

Для проверки корректности работы класса необходимо, чтобы выполнялись следующие модульные тесты:

```java
package by.vsu;

import org.junit.jupiter.api.Test;

import java.util.List;

import static org.junit.jupiter.api.Assertions.*;

class IntegerNumberTest {
	@Test
	void next1() {
		assertIterableEquals(List.of(3, 2, 1), new IntegerNumber(123));
	}

	@Test
	void next2() {
		assertIterableEquals(List.of(3, 0, 2, 0, 1), new IntegerNumber(10203));
	}

	@Test
	void next3() {
		assertIterableEquals(List.of(3, 2, 1), new IntegerNumber(-123));
	}

	@Test
	void next4() {
		assertIterableEquals(List.of(3, 0, 2, 0, 1), new IntegerNumber(-10203));
	}

	@Test
	void next5() {
		assertIterableEquals(List.of(0), new IntegerNumber(0));
	}
}
```

## Часть 3

Реализуйте класс, который с помощью итератора позволяет вывести $N$ первых простых числа. Для этого рекомендуется:

1. Объявить класс как реализующий интерфейсы `Iterator<Integer>` и `Iterable<Integer>`.

2. В полях класса хранить следующие целочисленные значения: количество генерируемых простых чисел $N$ (задавать значение этого поля через конструктор); индекс последнего сгенерированного простого числа $i$ (изначально равный 0); последнее сгенерированное простое число $p$ (изначально равное 1 для того, чтобы при первом обращении к методу `next()` получить число 2).

3. Добавить в класс поле, хранящее все сгенерированные до этого простые числа. Можно для этого использовать класс `ArrayList<Integer>`. Изначально список должен быть пустым.

4. При реализации интерфейса `Iterable<Integer>` в методе `iterator()` возвращать ссылку на сам объект класса-генератора (`this`).

5. При реализации интерфейса `Iterator<Integer>` в методе `hasNext()` проверять, чтобы индекс последнего сгенерированного простого числа был строго меньше количества генерируемых простых чисел ($i < N$).

6. При реализации интерфейса `Iterator<Integer>` в методе `next()` реализовать алгоритм получения следующего простого числа. Для этого сначала необходимо увеличить на 1 индекс последнего сгенерированного простого числа ($i$). Затем в цикле повторять следующие действия:

* Увеличить на единицу последнее сгенерированного простое число ($p$).
* Проверить, является ли число простым $p$, для этого в списке простых чисел, сгенерированных до этого, перебирать все простые числа $k$, такие, что $k \leqslant \sqrt{p}$ и проверять, делится ли $p$ на $k$ нацело (`p % k == 0`). Если число $p$ не делится на все ранее сгенерированные простые числа, лежащие в указанном диапазоне, то число $p$ является простым.

Эти действия продолжать, пока не будет найдено очередное простое число $p$. После этого добавить полученное простое число в список ранее сгенерированных простых чисел и вернуть число $p$ как результат работы метода.

Для проверки корректности работы генератора напишите модульный тест, который проверит корректность генерации первых 20-ти простых чисел.