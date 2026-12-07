

Задание 1



Одним запросом получите информацию о магазине, в котором обслуживается более 300 покупателей, и выведите в результат следующую информацию:



фамилия и имя сотрудника из этого магазина;



город нахождения магазина;



количество пользователей, закреплённых в этом магазине.





```

SELECT stor.store_id, st.first_name, st.last_name, cit.city, COUNT(cus.store_id) FROM store stor

LEFT JOIN staff st ON manager_staff_id=st.staff_id

LEFT JOIN city cit ON stor.address_id =cit.city_id

LEFT JOIN address a ON st.address_id = a.address_id

LEFT JOIN customer cus ON cus.store_id=st.staff_id

GROUP BY store_id;

SELECT COUNT(customer_id) FROM customer;

SELECT store_id FROM customer

GROUP BY store_id;



```







![alt_text](images/image1.png)





__Задание 2__



Получите количество фильмов, продолжительность которых больше средней продолжительности всех фильмов.





```

SELECT COUNT(film_id) 

FROM film 

WHERE length > (SELECT AVG(length) FROM film);

```







![alt_text](images/image2.png)





__Задание 3__



Получите информацию, за какой месяц была получена наибольшая сумма платежей, и добавьте информацию по количеству аренд за этот месяц.





![alt_text](images/image3.png)





__Задание 4__*



Посчитайте количество продаж, выполненных каждым продавцом. Добавьте вычисляемую колонку «Премия». Если количество продаж превышает 8000, то значение в колонке будет «Да», иначе должно быть значение «Нет».





![alt_text](images/image4.png)





__Задание 5__*



Найдите фильмы, которые ни разу не брали в аренду.





![alt_text](images/image5.png)





