# 🔐 RAII (Resource Acquisition Is Initialization)

👉 Ресурс привязан к объекту:

* ресурс создаётся в конструкторе
* освобождается в деструкторе

# Правило 3 / 5
Если есть управление ресурсом.


Для Rule of 3 нужно определить:
* destructor
* copy constructor
* copy assignment

Для Rule of 5 добавляется:
* move constructor
* move assignment

💡 Если есть new/delete → почти всегда нужен Rule of 5

# Copy vs Move

`A b = a;`
* копирует данные (deep copy)

`A b = std::move(a);`
* переносит ресурс
* исходный объект → валидный, но пустой