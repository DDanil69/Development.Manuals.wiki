# Введение

Разбирем на примерах такие ключевые слова, как `auto` и `decltype`.  
Также посмотрим совместное применение различных методов из `std` и затроним ключивое слово `constexpr`.
Зачем вообще нужно динамическое определения типов в с++?  
Нам часто приходится работать с асоциативными контейнерами, в частности с их итераторами или определенными пользовательскими типами.  
* Во первых мы можем не знать какой контейнер или тип используется.  
* Во вторых зачастую такой тип громоский и сложный, что проще использовать псевдоним для читаймости и удобства.

## Ключевое слово auto

В С++, `auto` позволяет компилятору автоматически определять тип переменной, упрощая сложные объявления типов и улучшая читаемость.
```
int main() {
    int a = 42; // Traditional declaration
    auto b = 42; // Type deduced automatically
    std::cout << "Value of b: " << b << std::endl; // Output: 42
    return 0;
}
```

## Ключевое слово decltype

Ключевое слово `decltype` определяет тип на основе выражения, что полезно в шаблонном программировании.
```
int main() {
    int x = 5;
    auto y = 10.5;
    // Using decltype to deduce the type of an expression
    auto result = decltype(y) (x + y);
    std::cout << result; // 15.5
    return 0;
}
```
Источники:
* [dynamic type declaration in c++](https://codesignal.com/learn/courses/advanced-functional-programming-techniques/lessons/dynamic-type-declaration-in-cpp)