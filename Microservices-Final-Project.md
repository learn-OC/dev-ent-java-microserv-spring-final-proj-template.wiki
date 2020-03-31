
# Overview:

These microservices REST Apis are about to provide the basic functionalities for book store access like search title/publisher, do inventory, add a book/publisher....


# Rest Apis:

## GitHub:

https://github.com/learn-OC/dev-ent-java-microserv-spring-final-proj-template

## URL :  

http://ec2-18-216-171-213.us-east-2.compute.amazonaws.com:8080/spring-proj-template/

## Methods:

### 1)printAllBooks:  print all books from book detail
Method: GET<br/>
URL Param: None<br/>
Success Response : 200<br/>
Sample Curl call:<br/>  
curl  http://ec2-18-216-171-213.us-east-2.compute.amazonaws.com:8080/spring-proj-template//printAllBooks<br/>
Expected Output:<br/>
			  SELECT * from book_detail:<br/
book_id,title, author, category, cost, inventory<br/>
1, Absalom,Absalom, Willam Kaulkner, action, 34.80, 0, <br/>
2, A time to kill, John Grisham, action, 22.50, 1, <br/>
3, East of Edden, John Steinbeck, romance, 22.50, 10, <br/>
4, Vile Bodies, Evelyn Waugh, romance, 32.50, 7, <br/>
5, Behold, here is poison, Georette Heyer, romance, 12.50, 20, <br/>
6, Band of brothers, Stephen E. Ambrose, fiction, 12.50, 20, <br/>
7, Mortal Engines, Philip Reeve, history, 18.50, 0, <br/>


### 2)printBookHasZeroInventoty :  print all books which have zero inventory<br/>
Method: GET<br/>
URL Param: None<br/>
Success Response : 200<br/>
Sample Curl call:  <br/>
curl  http://ec2-18-216-171-213.us-east-2.compute.amazonaws.com:8080/spring-proj-template//printBookHasZeroInventory<br/>
Expected Output:<br/>
SELECT * from book_detail where inventory = 0:<br/>
book_id,title, author, category, cost, inventory<br/>
1, Absalom,Absalom, Willam Kaulkner, action, 34.80, 0, <br/>
7, Mortal Engines, Philip Reeve, history, 18.50, 0, <br/>



### 3)showBookOnAllShelfs:  list all books on shelves and order them by shelf number<br/>
Method: GET<br/>
URL Param: None<br/>
Success Response : 200<br/>
Sample Curl call:  <br/>
curl  http://ec2-18-216-171-213.us-east-2.compute.amazonaws.com:8080/spring-proj-template//showBookOnAllShelfs<br/>
Expected Output:<br/>
select t1.shelf_number, t2.book_id, t2.title, t2.author, t2.category, t2.inventory, t2.cost from book_store t1 INNER JOIN book_detail t2 ON t1.book_id = t2.book_id order by t1.shelf_number;<br/>
 
shelf_number, book_id, title , author, category, inventory , cost<br/>
111, 6, Band of brothers, Stephen E. Ambrose, fiction, 12.50, 20, <br/>
111, 1, Absalom,Absalom, Willam Kaulkner, action, 34.80, 0, <br/>
112, 2, A time to kill, John Grisham, action, 22.50, 1, <br/>
113, 5, Behold, here is poison, Georette Heyer, romance, 12.50, 20, <br/>
113, 7, Mortal Engines, Philip Reeve, history, 18.50, 0, <br/>
113, 3, East of Edden, John Steinbeck, romance, 22.50, 10, <br/>
114, 4, Vile Bodies, Evelyn Waugh, romance, 32.50, 7, <br/>


### 4)findBookOnShelf : list all books from a specific shelf<br/>
Method: POST<br/>
URL Param: <br/>
shelfNum=[integer]<br/>
Required<br/>
		
Success Response : 200<br/>
Sample Curl call: <br/>
 curl -i -H "Accept: application/json" -H "Content-Type:application/json" -X POST “http://ec2-18-216-171-213.us-east-2.compute.amazonaws.com:8080/spring-proj-template//findBookOnShelf?shelfNum=111"<br/>
Expected Output:<br/>
select t1.shelf_number, t2.book_id, t2.title, t2.author, t2.category, t2.inventory, t2.cost from book_store t1 INNER JOIN book_detail t2 ON t1.book_id = t2.book_id where t1.shelf_number = 111;<br/>
 
shelf_number, book_id, title , author, category, inventory , cost<br/>
111, 1, Absalom,Absalom, Willam Kaulkner, action, 34.80, 0, <br/>
111, 6, Band of brothers, Stephen E. Ambrose, fiction, 12.50, 20, <br/>
111, 20, Mortal Enginges, Philip Reeve, action, 21.90, 20, <br/>
111, 21, Mortal Enginges, Philip Reeve, action, 21.90, 20, <br/>
111, 22, Mortal Enginges, Philip Reeve, action, 21.90, 20, <br/>
111, 24, Mortal Enginges, Philip Reeve, action, 21.90, 20, <br/>

### 5)findBookTitle :  search all books which have a substring which provided from URL param<br/>
Method: POST<br/>
URL Param: <br/>
title=[String]<br/>
Required<br/>
		<br/>
Success Response : 200<br/>
Sample Curl call: <br/>
 curl -i -H "Accept: application/json" -H "Content-Type:application/json" -X POST  --data "{\"title\":\"Ba\"}" “http://ec2-18-216-171-213.us-east-2.compute.amazonaws.com:8080/spring-proj-template//findBookTitle"<br/>
Expected Output:<br/>
select * from book_detail where title like '%Ba%';<br/>
book_id, title , author, category, cost, inventory<br/>
6, Band of brothers, Stephen E. Ambrose, fiction, 12.50, 20, <br/>
<br/>
### 6)getInventoryForBookId: get an inventory for specific bookid<br/>
Method: POST<br/>
URL Param: <br/>
bookid =[integer]<br/>
Required<br/>
		<br/>
Success Response : 200<br/>
Sample Curl call: <br/>
 curl -i -H "Accept: application/json" -H "Content-Type:application/json" -X POST “http://ec2-18-216-171-213.us-east-2.compute.amazonaws.com:8080/spring-proj-template//getInventoryForBookId?bookid=1”<br/>
 Expected Output:<br/>
select book_id, title, author, inventory, category from book_detail where book_id = 1;<br/>
<br/>
book_id, title, author, inventory, category<br/>
1, Absalom,Absalom, Willam Kaulkner, 0, action, <br/>
<br/>
### 7)findPublisherName:  find publisher name based on user input<br/>
Method: POST<br/>
URL Param: <br/>
name =[String]<br/>
Required<br/>
		<br/>
Success Response : 200<br/>
Sample Curl call: <br/>
 curl -i -H "Accept: application/json" -H "Content-Type:application/json" -X POST  --data "{\"name\":\"Ha\"}" “http://ec2-18-216-171-213.us-east-2.compute.amazonaws.com:8080/spring-proj-template//findPublisherName"<br/>
Expected Output:<br/>
select * from publisher_info where publisher_name like '%Ha%';<br/>
<br/>
publisher_id, book_id , publisher_name, city, state, country<br/>
2, 2, Hachette Livre, Cupertino, CA, USA, <br/>
3, 3, HarperCollins, San Jose, TX, USA, <br/>
<br/>
### 8)addBookDetail:  add a book into book_detail database table<br/>
Method: POST<br/>
URL Param: None<br/>
Data Param: <br/>
{“title”:[String],"author" : [String], “category”:[String],”cost”:[Decimal], “inventory”:[Int],”shelfNum”:[Int]}" <br/>
Required<br/>
		<br/>
Success Response : 200<br/>
Sample Curl call: <br/>
  curl -i -H "Accept: application/json" -H "Content-Type:application/json" -X POST --data "{\"title\":\"Mortal Enginges\",\"author\" : \"Philip Reeve\", \"category\":\"action\",\"cost\":21.9,\"inventory\":20,\"shelfNum\":111}" “http://ec2-18-216-171-213.us-east-2.compute.amazonaws.com:8080/spring-proj-template//addBookDetail”<br/>
 Expected Output:<br/>
			Number of row added into 'book_detail' and 'book_store' = 1  with book_id  = 22<br/>
### 9)addpublisher : add publisher info into publisher_info<br/>
Method: POST<br/>
URL Param: None<br/>
Data Param: <br/>
{“bookid”:[Int], “publisher_name": [String],"city": [String], "state":  [String], "country":  [String]}<br/>
Required<br/>
“bookid” must existing in book_store<br/>
		<br/>
Success Response : 200<br/>
Sample Curl call: <br/>
 curl -i -H "Accept: application/json" -H "Content-Type:application/json" -X POST --data "{\"bookid\":1, \"publisher_name\":\"Stephen King\",\"city\":\"San Jose\", \"state\": \"CA\", \"country\": \"USA\"}" “http://ec2-18-216-171-213.us-east-2.compute.amazonaws.com:8080/spring-proj-template/addPublisher”<br/>
 Expected Output:<br/>
			** Added 1 row in publisher_info <br/>
<br/>
### 10)findBookWithCategory :  find all books has the search category<br/>
Method: POST<br/>
URL Param: None<br/>
Data Param: <br/>
{”name”:[String]}<br/>
Required<br/>
		<br/>
Success Response : 200<br/>
Sample Curl call:<br/>
curl -i -H "Accept: application/json" -H "Content-Type:application/json" -X POST  --data "{\"name\":\"action\"}" “http://ec2-18-216-171-213.us-east-2.compute.amazonaws.com:8080/spring-proj-template/findBookByCategory"<br/>
Expected Output: <br/>
select * from book_detail where  category  like '%action%';<br/>
 <br/>
book_id, title , author, category, cost, inventory<br/>
1, Absalom,Absalom, Willam Kaulkner, action, 34.80, 0, <br/>
2, A time to kill, John Grisham, action, 22.50, 1, <br/>
20, Mortal Enginges, Philip Reeve, action, 21.90, 20, <br/>
21, Mortal Enginges, Philip Reeve, action, 21.90, 20, <br/>
22, Mortal Enginges, Philip Reeve, action, 21.90, 20, <br/>
24, Mortal Enginges, Philip Reeve, action, 21.90, 20, <br/>
25, Mortal Enginges, Philip Reeve, action, 21.90, 20, <br/>
<br/>
## How to run it locally:<br/>
<br/>
Assume you have IntelliJ installed in your laptop and your AWS server is ready<br/>
1)Goto https://github.com/learn-OC/dev-ent-java-microserv-spring-final-proj-template and ‘Fork’<br/>
2)Open IntelliJ<br/>
3)File->New->Project From Version Control<br/>
4)enter your github<br/>
5)right click on ‘src/main/java/JDBCApplication.java and ‘Run’<br/>
6)Goto the terminal and run Curl command like<br/>
curl http://localhost:8080/printAllBooks<br/>
curl -i -H "Accept: application/json" -H "Content-Type:application/json" -X POST “http://localhost:8080/findBookOnShelf?shelfNum=111”	<br/>
7)If you want to use Postman,  use below steps:<br/>
for ‘GET’ call,   put http://localhost:8080/printAllBooks into url<br/>
for ‘POST’ call,  put http://localhost:8080/findBookTitle into url and put {“title”: “Ba”} into ‘Body’ tab<br/>
<br/>

## How to debug it locally:<br/>
<br/>
Assume you have IntelliJ installed in your laptop and your AWS server is ready<br/>
1)Goto https://github.com/learn-OC/dev-ent-java-microserv-spring-final-proj-template and ‘Fork’<br/>
2)Open IntelliJ<br/>
3)File->New->Project From Version Control<br/>
4)enter your github<br/>
5)right click on ‘src/main/java/JDBCApplication.java and ‘Debug JDBCApplication’<br/>
6)In Postman,  <br/>
for ‘GET’ call,   put http://localhost:8080/printAllBooks into url<br/>
7)Set a breakpoint where you want to trace<br/>
8)From Postman, hit ‘Send’ and debug it from there<br/>
<br/>
