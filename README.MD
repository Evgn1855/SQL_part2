

\_\_Задание 1\_\_



Одним запросом получите информацию о магазине, в котором обслуживается более 300 покупателей, и выведите в результат следующую информацию:



фамилия и имя сотрудника из этого магазина;



город нахождения магазина;



количество пользователей, закреплённых в этом магазине.





```

SELECT stor.store\_id, st.first\_name, st.last\_name, cit.city, COUNT(cus.store\_id) FROM store stor

LEFT JOIN staff st ON manager\_staff\_id=st.staff\_id

LEFT JOIN city cit ON stor.address\_id =cit.city\_id

LEFT JOIN address a ON st.address\_id = a.address\_id

LEFT JOIN customer cus ON cus.store\_id=st.staff\_id

GROUP BY store\_id;

SELECT COUNT(customer\_id) FROM customer;

SELECT store\_id FROM customer

GROUP BY store\_id;



```







!\[alt\_text](images/image1.png "image\_tooltip")





\_\_Задание 2\_\_



Получите количество фильмов, продолжительность которых больше средней продолжительности всех фильмов.





```

SELECT COUNT(film\_id) 

FROM film 

WHERE length > (SELECT AVG(length) FROM film);

```







!\[alt\_text](images/image2.png "image\_tooltip")





\_\_Задание 3\_\_



Получите информацию, за какой месяц была получена наибольшая сумма платежей, и добавьте информацию по количеству аренд за этот месяц.





!\[alt\_text](images/image3.png "image\_tooltip")





\_\_Задание 4\_\_\*



Посчитайте количество продаж, выполненных каждым продавцом. Добавьте вычисляемую колонку «Премия». Если количество продаж превышает 8000, то значение в колонке будет «Да», иначе должно быть значение «Нет».





!\[alt\_text](images/image4.png "image\_tooltip")





\_\_Задание 5\_\_\*



Найдите фильмы, которые ни разу не брали в аренду.





!\[alt\_text](images/image5.png "image\_tooltip")





