## Name:Naga Sirisha Sunkara
## Class ID:
## Team ID:
##Technical partners details:
## Name:Vinay Santhosham
## Class ID:

# Objective:
The main objective of this lab assignment is :
## Task 1:
Validation of password for UMKC web application with the given criteria
## Task 2:
Functions that accepts the sentence from the user and displays the middle word,longest word and reverse all the words in the sentence 
## Task 3:
Code to find triplets in the list which gives the sum of zero.
## Task 4:
Two lists having the students attending python class and web class.Task is to find out the list of students attending both and list of students who are uncommon in both
## Task 5:

## Task 6:
To create random vector of size 15 having only Integers in the range 0-20 and find out the frequent number in the vector. list

## Task1:Validation of password:

The password should contain 6-16 characters,one upper case,one lower case,one special character $@!*
We have used regular expression module to validate the password criteria.The user has to give the password until he enters the valid password.
### Code:

![](https://github.com/sirisha1206/Python/blob/master/Lab/Lab1/Documentation/1q_c.PNG)

### Output:

![](https://github.com/sirisha1206/Python/blob/master/Lab/Lab1/Documentation/1q_o.PNG)

## Task2:functions to find the largest ,middle in the given sentence and reverse of the sentence

User has to give the input as sentence.To find out the middle word we have to count the number of words in the sentence .If the number of words are even then it has two middle words with indices i.e.,len(list)/2 -1 and len(list)/2 and if the number of words are odd then it has one middle word len(list)/2.
To find out the longest word in the sentence we use max(list,key=len) function.
To get the reverse of each word in the sentence we iterated through the each word and reversed the word using word[::-1] and added it to the reverse_sentence variable.
### Code:

![](https://github.com/sirisha1206/Python/blob/master/Lab/Lab1/Documentation/2q_c.PNG)

### Output:

![](https://github.com/sirisha1206/Python/blob/master/Lab/Lab1/Documentation/2q_o.PNG)
