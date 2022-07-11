## Basic MDArray Uses

### MDArray Properties

Example program:
```
#include <iostream>
#include <scilib/linalg.h>
#include <scilib/mdarray.h>

int main()
{
    Sci::Vector<int> v1 = {10, 20, 30, 40};
    std::cout << "v1 = " << v1 << "\n\n";

    Sci::Vector<int> v2(5);
    Sci::Linalg::fill(v2, 1);
    std::cout << "v2 = " << v2 << '\n';

    Sci::Matrix<int> m1 = {{1, 2, 3, 4}, {5, 6, 7, 8}, {9, 10, 11, 12}};
    std::cout << "m1.rank() =    " << m1.rank() << '\n';
    std::cout << "m1.extent(0) = " << m1.extent(0) << '\n';
    std::cout << "m1.extent(1) = " << m1.extent(1) << "\n\n";
    std::cout << "m1 = " << m1 << '\n';

    Sci::Matrix<int> m2(m1);
    m2(0, 0) = 0;
    std::cout << "m2.size() =    " << m2.size() << '\n';
    std::cout << "m2.extent(0) = " << m2.extent(0) << '\n';
    std::cout << "m2.extent(1) = " << m2.extent(1) << "\n\n";
    std::cout << "m2 = " << m2 << '\n';

    m2.resize(4, 4);
    m2 = 5;
    std::cout << "m2.size() =    " << m2.size() << '\n';
    std::cout << "m2.extent(0) = " << m2.extent(0) << '\n';
    std::cout << "m2.extent(1) = " << m2.extent(1) << "\n\n";
    std::cout << "m2 = " << m2 << "\n\n";

    Sci::Linalg::fill(Sci::diag(m2), 0);
    std::cout << "m2.size() =    " << m2.size() << '\n';
    std::cout << "m2.extent(0) = " << m2.extent(0) << '\n';
    std::cout << "m2.extent(1) = " << m2.extent(1) << "\n\n";
    std::cout << "m2 = " << m2 << "\n\n";

    using const_view_type = Sci::Matrix<int>::const_view_type;

    const_view_type m2_view = m2.view();
    std::cout << "m2_view.size() =    " << m2_view.size() << '\n';
    std::cout << "m2_view.extent(0) = " << m2_view.extent(0) << '\n';
    std::cout << "m2_view.extent(1) = " << m2_view.extent(1) << "\n\n";
    std::cout << "m2_view = ";
    Sci::print(std::cout, m2_view);
    std::cout << "\n\n";
}
```
Generated output:
```
v1 = 4
{       10        20        30        40 }


v2 = 5
{        1         1         1         1         1 }

m1.rank() =    2
m1.extent(0) = 3
m1.extent(1) = 4

m1 = 3 x 4
{        1         2         3         4
         5         6         7         8
         9        10        11        12 }

m2.size() =    12
m2.extent(0) = 3
m2.extent(1) = 4

m2 = 3 x 4
{        0         2         3         4
         5         6         7         8
         9        10        11        12 }

m2.size() =    16
m2.extent(0) = 4
m2.extent(1) = 4

m2 = 4 x 4
{        5         5         5         5
         5         5         5         5
         5         5         5         5
         5         5         5         5 }


m2.size() =    16
m2.extent(0) = 4
m2.extent(1) = 4

m2 = 4 x 4
{        0         5         5         5
         5         0         5         5
         5         5         0         5
         5         5         5         0 }


m2_view.size() =    16
m2_view.extent(0) = 4
m2_view.extent(1) = 4

m2_view = 4 x 4
{        0         5         5         5
         5         0         5         5
         5         5         0         5
         5         5         5         0 }
```

### Subscripting and Slicing

Example program:
```
#include <iostream>
#include <scilib/mdarray.h>

int main()
{
    Sci::Matrix<int> m = {{1, 2, 3, 4}, {5, 6, 7, 8}, {9, 10, 11, 12}};
    std::cout << "matrix:\n" << m << '\n';

    Sci::Vector<int> r = Sci::row(m, 1);
    std::cout << "m.row(1):\n" << r << '\n';

    Sci::Vector<int> c = Sci::column(m, 2);
    std::cout << "m.column(2):\n" << c << '\n';

    auto sub = Sci::slice(m, Sci::seq(1, 3), Sci::seq(1, 4));
    std::cout << "m.sub:\n";
    Sci::print(std::cout, sub);
    std::cout << '\n';

    Sci::apply(sub, [&](int& i) { i *= -1; });
    std::cout << "matrix:\n" << m << '\n';
}
```
Generated output:
```
matrix:
3 x 4
{        1         2         3         4
         5         6         7         8
         9        10        11        12 }

m.row(1):
4
{        5         6         7         8 }

m.column(2):
3
{        3         7        11 }

m.sub:
2 x 3
{        6         7         8
        10        11        12 }

matrix:
3 x 4
{        1         2         3         4
         5        -6        -7        -8
         9       -10       -11       -12 }
```
