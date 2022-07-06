/* --------------------
   Case Study Questions
   --------------------*/

-- 1. What is the total amount each customer spent at the restaurant?
-- 2. How many days has each customer visited the restaurant?
-- 3. What was the first item from the menu purchased by each customer?
-- 4. What is the most purchased item on the menu and how many times was it purchased by all customers?
-- 5. Which item was the most popular for each customer?
-- 6. Which item was purchased first by the customer after they became a member?
-- 7. Which item was purchased just before the customer became a member?
-- 8. What is the total items and amount spent for each member before they became a member?
-- 9.  If each $1 spent equates to 10 points and sushi has a 2x points multiplier - how many points would each customer have?
-- 10. In the first week after a customer joins the program (including their join date) they earn 2x points on all items, not just sushi - how many points do customer A and B have at the end of January?

-- Example Query:

/*
1. 
SELECT
  	customer_id,
	sum(price)
FROM sales s
inner join menu m on s.product_id = m.product_id
group by s.customer_id
  	
2.
SELECT
  	customer_id,
	count (order_date)
FROM sales
group by customer_id;

3. 
SELECT customer_id,
       first_purchased_item 
FROM (SELECT s.customer_id AS customer_id,
	   RANK() OVER(PARTITION BY s.customer_id ORDER BY s.order_date ASC) AS purchase_order,
       m.product_name AS first_purchased_item 
FROM sales AS s 
INNER JOIN menu AS m 
ON s.product_id = m.product_id 
) t
WHERE purchase_order = 1;

4.
select m.product_name, count(s.product_id) as most_purchased
from sales s inner join menu m on s.product_id = m.product_id
group by m.product_name
order by most_purchased desc 
limit 1

5. 
select customer_id, product_name, most_favor from
(SELECT s.customer_id, 
       m.product_name,
       COUNT(s.product_id),
       rank() over ( partition by s.customer_id order by COUNT(s.product_id)desc) as most_favor
FROM dannys_diner.sales AS s 
LEFT JOIN dannys_diner.menu AS m
ON s.product_id = m.product_id 
GROUP BY 1,2
order by s.customer_id) t 
where most_favor = 1

6.
select customer_id, product_name from
(SELECT s.customer_id as customer_id,
       m.product_name as product_name,
	  s.order_date as order_date,
	  r.join_date as join_date,
	  rank() over (partition by s.customer_id order by order_date asc) as first_purchase_as_member
	  
FROM sales AS s 
INNER JOIN menu AS m 
ON s.product_id = m.product_id 
inner join members as r on r.customer_id = s.customer_id
where s.order_date >= r.join_date
order by s.customer_id) t
where first_purchase_as_member = 1

7. 
select customer_id, product_name from
(SELECT s.customer_id as customer_id,
       m.product_name as product_name,
	  s.order_date as order_date,
	  r.join_date as join_date,
	  rank() over (partition by s.customer_id order by order_date desc) as first_purchase_as_member
	  
FROM sales AS s 
INNER JOIN menu AS m 
ON s.product_id = m.product_id 
inner join members as r on r.customer_id = s.customer_id
where s.order_date < r.join_date
order by s.customer_id) t
where first_purchase_as_member = 1

8. 
with total as
(select s.customer_id, sum(m.price) as total_money, m.product_name
from sales s inner join menu m on s.product_id = m.product_id
inner join members t on s.customer_id = t.customer_id
where s.order_date < t.join_date
group by s.customer_id, m.product_name)

select customer_id, 
count(total.product_name) over (partition by customer_id) as total_item,
sum(total.total_money) over (partition by customer_id) as tt
from total

  
9. select s.customer_id, sum(
CASE 
	WHEN m.product_name = 'sushi' then 20 * price
	else 10 * price
end
) as total_points

from sales s inner join menu m on s.product_id = m.product_id
group by s.customer_id
order by s.customer_id

10. 
select s.customer_id, sum(
CASE 
	WHEN m.product_name = 'sushi' then 20 * price
	when s.order_date between t.join_date and t.join_date + 7 then 20*price
	else 10 * price
end
) as total_points

from members t left join sales s on t.customer_id = s.customer_id
inner join menu m on s.product_id = m.product_id
where s.order_date <= '2021-01-31'
group by s.customer_id
order by s.customer_id