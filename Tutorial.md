## Basic MDArray Uses

### MDArray Properties
[back to top](https://github.com/stigrs/scilib/wiki/Tutorial)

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
[back to top](https://github.com/stigrs/scilib/wiki/Tutorial)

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

### Transpose Matrix
[back to top](https://github.com/stigrs/scilib/wiki/Tutorial)

Example program:
```
#include <iostream>
#include <scilib/linalg.h>
#include <scilib/mdarray.h>

int main()
{
    Sci::Matrix<int> m = {{1, 2, 3, 4}, {5, 6, 7, 8}, {9, 10, 11, 12}};
    std::cout << "matrix:\n" << m << '\n';

    auto mt = Sci::Linalg::transposed(m);
    std::cout << "transposed matrix:\n";
    Sci::print(std::cout, mt.view());
}
```
Generated output:
```
matrix:
3 x 4
{        1         2         3         4
         5         6         7         8
         9        10        11        12 }

transposed matrix:
4 x 3
{        1         5         9
         2         6        10
         3         7        11
         4         8        12 }
```

## Linear Algebra

### Basic Linear Algebra
[back to top](https://github.com/stigrs/scilib/wiki/Tutorial)

Example program:
```
#include <iostream>
#include <scilib/mdarray.h>

int main()
{
    Sci::Vector<double> x = {1.0, 2.0, 3.0};
    Sci::Vector<double> y = {2.0, 4.0, 6.0};

    std::cout << 2.0 * x + y << '\n';
}
```
Generated output:
```
3
{        4         8        12 }
```

### Matrix Power
[back to top](https://github.com/stigrs/scilib/wiki/Tutorial)

Example program:
```
#include <scilib/linalg.h>
#include <scilib/mdarray.h>

int main()
{
    using namespace Sci;
    using namespace Sci::Linalg;

    Matrix<double, stdex::layout_left> M = {{0.0, -1.0}, {1.0, 0.0}};
    std::cout << "M = \n" << M << '\n';

    auto res = matrix_power(M, 0);
    std::cout << "matrix_power(M, 0) = \n" << res << '\n';

    res = matrix_power(M, 1);
    std::cout << "matrix_power(M, 1) = \n" << res << '\n';

    res = matrix_power(M, 2);
    std::cout << "matrix_power(M, 2) = \n" << res << '\n';

    res = matrix_power(M, 3);
    std::cout << "matrix_power(M, 3) = \n" << res << '\n';

    res = matrix_power(M, -3);
    std::cout << "matrix_power(M, -3) = \n" << res << '\n';

    res = matrix_power(M, 6);
    std::cout << "matrix_power(M, 6) = \n" << res << '\n';
}
```
Generated output:
```
M =
2 x 2
{        0        -1
         1         0 }

matrix_power(M, 0) =
2 x 2
{        1         0
         0         1 }

matrix_power(M, 1) =
2 x 2
{        0        -1
         1         0 }

matrix_power(M, 2) =
2 x 2
{       -1         0
         0        -1 }

matrix_power(M, 3) =
2 x 2
{        0         1
        -1         0 }

matrix_power(M, -3) =
2 x 2
{        0        -1
         1         0 }

matrix_power(M, 6) =
2 x 2
{       -1         0
         0        -1 }
```

### Matrix Exponential
[back to top](https://github.com/stigrs/scilib/wiki/Tutorial)

### Matrix Inversion
[back to top](https://github.com/stigrs/scilib/wiki/Tutorial)

### Matrix Decomposition
[back to top](https://github.com/stigrs/scilib/wiki/Tutorial)

### Eigensolvers
[back to top](https://github.com/stigrs/scilib/wiki/Tutorial)

### Solve Linear System of Equations
[back to top](https://github.com/stigrs/scilib/wiki/Tutorial)

### Linear Least Squares
[back to top](https://github.com/stigrs/scilib/wiki/Tutorial)

## Initial Value Problems
[back to top](https://github.com/stigrs/scilib/wiki/Tutorial)

Example program:
```
#include <iostream>
#include <scilib/integrate.h>
#include <scilib/mdarray.h>

Sci::Vector<double> lorentz(double /* t */, const Sci::Vector<double>& y)
{
    Sci::Vector<double> ydot(3);

    const double sigma = 10.0;
    const double R = 28.0;
    const double b = 8.0 / 3.0;

    ydot(0) = sigma * (y(1) - y(0));
    ydot(1) = R * y(0) - y(1) - y(0) * y(2);
    ydot(2) = -b * y(2) + y(0) * y(1);

    return ydot;
}

int main()
{
    Sci::Vector<double> y(3);
    y(0) = 10.0;
    y(1) = 1.0;
    y(2) = 1.0;

    double t0 = 0.0;
    double tf = 0.1;

    for (int i = 0; i < 5; ++i) {
        Sci::Integrate::solve_ivp(lorentz, t0, tf, y);
        tf += 0.1;
        std::cout << "At t = " << t0 << ", y = " << y(0) << " " << y(1) << " " << y(2) << '\n';
    }
}
```
Generated output:
```
At t = 0.1, y = 12.4201 22.1327 11.9965
At t = 0.2, y = 19.5001 16.2247 45.2585
At t = 0.3, y = 6.61359 -7.93157 37.7356
At t = 0.4, y = -2.96399 -8.25055 28.2875
At t = 0.5, y = -6.21703 -8.27847 25.1685
```

## Statistics
[back to top](https://github.com/stigrs/scilib/wiki/Tutorial)
