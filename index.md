---
title: Kỉ niệm với định lý Stewart
author: Namlete
---

**Định lý Stewart**: Cho tam giác ABC, từ A ta kẻ xuống đoạn thẳng BC, lấy điểm D làm chuẩn, đặt $AB = c, AC = b, BC = a, AD = d, BD = m, CD = n$ ta có: 
$$
b^2m + c^2n = a(d^2+mn)
$$

*Chứng minh*: 

Định lý $\cos$ từ tam giác ADC ta có: 

$$
d^2 = b^2 + n^2 - 2 \cdot b \cdot n \cos(ACD) 
$$

Ta thấy góc ACD trong tam giác ADC cũng chính là góc ACB trong tam giác lớn ABC nên ta có 

$$
d^2 
= 
b^2 + n^2 + n \cdot \frac{(c^2 - (b^2 + a^2))}{a} 
$$

Từ đây ta suy ra: 

$$
\begin{gather*}
ad^2 = ab^2 + an^2 + c^2n - b^2n - a^2n \\
\Leftrightarrow ad^2 = b^2(a-n) + an(n-a) + c^2n
\end{gather*}
$$

Ta tiếp tục thay $a - n = m$ vào biểu thức trên ta được điều phải chứng minh:

$$
\begin{gather*}
ad^2 = b^2m - anm + c^2n \\
\Leftrightarrow b^2m + c^2n = a(d^2+mn)
\end{gather*}
$$