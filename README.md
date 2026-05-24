# Whatsapp-dbms-project
Create Database
Run this:
CREATE DATABASE whatsapp_project;
Process: creates a new database named whatsapp_project.
________________________________________
Select Database
USE whatsapp_project;
Process: tells MySQL to use this database.
________________________________________



Create 10 Tables
________________________________________
1. USERS
CREATE TABLE users(
user_id INT PRIMARY KEY,
username VARCHAR(50),
phone VARCHAR(15),
status VARCHAR(30)
);
________________________________________
2. CHATS
CREATE TABLE chats(
chat_id INT PRIMARY KEY,
chat_type VARCHAR(20)
);
________________________________________
3. CHAT_MEMBERS
CREATE TABLE chat_members(
chat_id INT,
user_id INT,
role VARCHAR(20),
PRIMARY KEY(chat_id,user_id),
FOREIGN KEY(chat_id) REFERENCES chats(chat_id),
FOREIGN KEY(user_id) REFERENCES users(user_id)
);
________________________________________
4. MESSAGES
CREATE TABLE messages(
message_id INT PRIMARY KEY,
chat_id INT,
sender_id INT,
message_text VARCHAR(200),
FOREIGN KEY(chat_id) REFERENCES chats(chat_id),
FOREIGN KEY(sender_id) REFERENCES users(user_id)
);
________________________________________
5. MESSAGE_STATUS
CREATE TABLE message_status(
status_id INT PRIMARY KEY,
message_id INT,
status VARCHAR(20),
FOREIGN KEY(message_id) REFERENCES messages(message_id)
);
________________________________________
6. GROUPS_INFO
CREATE TABLE groups_info(
group_id INT PRIMARY KEY,
group_name VARCHAR(50),
created_by INT,
FOREIGN KEY(created_by) REFERENCES users(user_id)
);
________________________________________
7. CONTACTS
CREATE TABLE contacts(
contact_id INT PRIMARY KEY,
user_id INT,
contact_user_id INT,
FOREIGN KEY(user_id) REFERENCES users(user_id),
FOREIGN KEY(contact_user_id) REFERENCES users(user_id)
);
________________________________________
8. CALLS
CREATE TABLE calls(
call_id INT PRIMARY KEY,
caller_id INT,
receiver_id INT,
duration INT,
FOREIGN KEY(caller_id) REFERENCES users(user_id),
FOREIGN KEY(receiver_id) REFERENCES users(user_id)
);
________________________________________
9. MEDIA
CREATE TABLE media(
media_id INT PRIMARY KEY,
message_id INT,
file_name VARCHAR(100),
FOREIGN KEY(message_id) REFERENCES messages(message_id)
);
________________________________________
10. REACTIONS
CREATE TABLE reactions(
reaction_id INT PRIMARY KEY,
message_id INT,
user_id INT,
reaction VARCHAR(20),
FOREIGN KEY(message_id) REFERENCES messages(message_id),
FOREIGN KEY(user_id) REFERENCES users(user_id)
);


Verify Tables
SHOW TABLES;
You should see 10 tables.
________________________________________


Insert Sample Data
1. USERS (15 rows, all unique)
INSERT INTO users VALUES
(1,'Aarav','9000000001','Online'),
(2,'Diya','9000000002','Busy'),
(3,'Vivaan','9000000003','Offline'),
(4,'Anaya','9000000004','Online'),
(5,'Krish','9000000005','Busy'),
(6,'Ishita','9000000006','Offline'),
(7,'Arjun','9000000007','Online'),
(8,'Meera','9000000008','Busy'),
(9,'Rohan','9000000009','Offline'),
(10,'Sneha','9000000010','Online'),
(11,'Kabir','9000000011','Busy'),
(12,'Priya','9000000012','Offline'),
(13,'Rahul','9000000013','Online'),
(14,'Neha','9000000014','Busy'),
(15,'Kiran','9000000015','Offline');
________________________________________
2. CHATS (15 rows, unique ids)
INSERT INTO chats VALUES
(1,'private'),
(2,'group'),
(3,'private'),
(4,'group'),
(5,'private'),
(6,'group'),
(7,'private'),
(8,'group'),
(9,'private'),
(10,'group'),
(11,'private'),
(12,'group'),
(13,'private'),
(14,'group'),
(15,'private');
________________________________________
3. CHAT_MEMBERS (15 unique pairs)
INSERT INTO chat_members VALUES
(1,1,'member'),
(2,2,'admin'),
(3,3,'member'),
(4,4,'member'),
(5,5,'admin'),
(6,6,'member'),
(7,7,'member'),
(8,8,'admin'),
(9,9,'member'),
(10,10,'member'),
(11,11,'admin'),
(12,12,'member'),
(13,13,'member'),
(14,14,'admin'),
(15,15,'member');
________________________________________
4. MESSAGES (15 unique messages)
INSERT INTO messages VALUES
(1,1,1,'Hello'),
(2,2,2,'Hi there'),
(3,3,3,'Good morning'),
(4,4,4,'How are you'),
(5,5,5,'Doing great'),
(6,6,6,'Project submitted'),
(7,7,7,'Meeting at 5'),
(8,8,8,'Okay noted'),
(9,9,9,'Completed'),
(10,10,10,'Welcome'),
(11,11,11,'Thank you'),
(12,12,12,'See you soon'),
(13,13,13,'Bye'),
(14,14,14,'Good night'),
(15,15,15,'Take care');
________________________________________
5. MESSAGE_STATUS (15 rows, repeated values allowed, unique ids)
INSERT INTO message_status VALUES
(1,1,'Read'),
(2,2,'Sent'),
(3,3,'Delivered'),
(4,4,'Read'),
(5,5,'Sent'),
(6,6,'Delivered'),
(7,7,'Read'),
(8,8,'Sent'),
(9,9,'Delivered'),
(10,10,'Read'),
(11,11,'Sent'),
(12,12,'Delivered'),
(13,13,'Read'),
(14,14,'Sent'),
(15,15,'Delivered');
________________________________________
6. GROUPS_INFO (15 unique groups)
INSERT INTO groups_info VALUES
(1,'Friends',1),
(2,'Family',2),
(3,'Office',3),
(4,'College',4),
(5,'Project',5),
(6,'Sports',6),
(7,'Travel',7),
(8,'Music',8),
(9,'Gaming',9),
(10,'Books',10),
(11,'Movies',11),
(12,'Study',12),
(13,'Coding',13),
(14,'Team',14),
(15,'Events',15);
________________________________________
7. CONTACTS (15 unique relationships)
INSERT INTO contacts VALUES
(1,1,2),
(2,2,3),
(3,3,4),
(4,4,5),
(5,5,6),
(6,6,7),
(7,7,8),
(8,8,9),
(9,9,10),
(10,10,11),
(11,11,12),
(12,12,13),
(13,13,14),
(14,14,15),
(15,15,1);
________________________________________
8. CALLS (15 unique rows)
INSERT INTO calls VALUES
(1,1,2,120),
(2,2,3,150),
(3,3,4,180),
(4,4,5,210),
(5,5,6,240),
(6,6,7,270),
(7,7,8,300),
(8,8,9,330),
(9,9,10,360),
(10,10,11,390),
(11,11,12,420),
(12,12,13,450),
(13,13,14,480),
(14,14,15,510),
(15,15,1,540);
________________________________________
9. MEDIA (15 unique files)
INSERT INTO media VALUES
(1,1,'img1.jpg'),
(2,2,'img2.jpg'),
(3,3,'img3.jpg'),
(4,4,'img4.jpg'),
(5,5,'img5.jpg'),
(6,6,'img6.jpg'),
(7,7,'img7.jpg'),
(8,8,'img8.jpg'),
(9,9,'img9.jpg'),
(10,10,'img10.jpg'),
(11,11,'img11.jpg'),
(12,12,'img12.jpg'),
(13,13,'img13.jpg'),
(14,14,'img14.jpg'),
(15,15,'img15.jpg');
________________________________________
10. REACTIONS (15 rows, ids unique)
INSERT INTO reactions VALUES
(1,1,1,'Like'),
(2,2,2,'Love'),
(3,3,3,'Haha'),
(4,4,4,'Wow'),
(5,5,5,'Like'),
(6,6,6,'Love'),
(7,7,7,'Haha'),
(8,8,8,'Wow'),
(9,9,9,'Like'),
(10,10,10,'Love'),
(11,11,11,'Haha'),
(12,12,12,'Wow'),
(13,13,13,'Like'),
(14,14,14,'Love'),
(15,15,15,'Haha');



Run 15 Queries
Query 1: Display all users
SELECT * FROM users;
________________________________________
Query 2: Display all chats
SELECT * FROM chats;
________________________________________
Query 3: Display all messages
SELECT * FROM messages;
________________________________________
Query 4: Count users
SELECT COUNT(*) FROM users;
________________________________________
Query 5: Count chats
SELECT COUNT(*) FROM chats;
________________________________________
Query 6: Count messages
SELECT COUNT(*) FROM messages;
________________________________________
Query 7: Show only online users
SELECT * FROM users
WHERE status='Online';
________________________________________
Query 8: Show group chats
SELECT * FROM chats
WHERE chat_type='group';
________________________________________
Query 9: Show messages by Hani
SELECT message_text
FROM messages
WHERE sender_id=1;
________________________________________
Query 10: Latest message
SELECT *
FROM messages
ORDER BY sent_time DESC
LIMIT 1;
________________________________________
Query 11: Show group members
SELECT *
FROM chat_members
WHERE chat_id=2;
________________________________________
Query 12: Find admin
SELECT *
FROM chat_members
WHERE role='admin';
________________________________________
Query 13: Update user status
UPDATE users
SET status='Away'
WHERE user_id=1;
________________________________________
Query 14: Delete a message
DELETE FROM messages
WHERE message_id=3;
________________________________________
Query 15: Show all table names
SHOW TABLES;

The project was done in WorkBench
