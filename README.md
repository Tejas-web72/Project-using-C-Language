Name:Tejas Praful Takalikar
Department:Computer Engineering
Division:CE2
Roll no:54

Research
JEE is considered as one of the very prestigious examinations in India. After clearing this exam you can get admission to top institutes like IIT,NIT,IIIT and others. To appear for this exam their are certain criterias which are as follows:
1.Age Limit
There is no upper age limit to appear for JEE Main.


However, for certain specific admissions (like some institutes), age criteria might apply.


2. Educational Qualification:
Candidates should have passed the 10+2 examination or equivalent from a recognized board.



Candidates must have studied Physics, Chemistry, and Mathematics as compulsory subjects in their 12th or equivalent.


3. Number of Attempts:
A candidate can attempt JEE Main up to 3 consecutive years.


Since the exam is conducted twice a year, candidates have a total of 6 attempts.


4. Subjects Required:
Candidates must have taken Physics, Chemistry, and Mathematics in Class 12 or equivalent.
5. Qualifying marks:
For admission to NITs, IIITs, and other Centrally Funded Technical Institutes, candidates need to secure at least 75% marks in the 12th board exam or be in the top 20 percentile of their board.


For SC/ST candidates, the qualifying marks criterion is relaxed to 65%.


6. Other Requirements:
Candidates must satisfy any additional requirements set by specific institutes or states (if applying through state quotas or other channels).


Analysis
Through the above research we understand the eligibility for JEE examination.It allows only those candidates who have scored 75% and above in their board exam and there are other some criterias.


Ideate
As there are some criterias for a student to appear in JEE examination ,it is important for every student to know weather they are eligible for the exam or not.For this purpose we will create such system in which the student will give all information which is asked and then we will display whether the student is eligible for the examination or not.This will ensure the clarity to the students and this would also  be helpful for the students.

Build
In this phase actual coding was conducted.The following  components were developed.

Code

include<stdio.h>
void main()
{  
    printf("Welcome dear student\n Have you scored 75 percent or above in your HSC board exam ");
    int n;
    printf("\n1.yes \n 2.no \n 3.more than 65 percent but sc/st candidates \n-----------");
    scanf("%d",&n);
    if(n==1) { printf("yes u can appear for your exam");}
    else if (n==3) { printf("yes u can appear for your exam");}
    else if (n>3){printf(" it seems like something went wrong");}
    else { printf("sorry \nyou can't appear for exam\n");}
    printf("\nAre you a PCM Student\n1.Yes\n2.No");
    scanf("%d",&n);
    if(n==1){printf("yes you can appear for  JEE  exam");}
    else if (n==2){printf("You can't appear for JEE exam");}
}



Testing
Welcome dear student
 Have you scored 75 percent or above in your HSC board exam 
1.yes 
 2.no 
 3.more than 65 percent but sc/st candidates 
-----------1
yes u can appear for your exam




Welcome dear student
 Have you scored 75 percent or above in your HSC board exam 
1.yes 
 2.no 
 3.more than 65 percent but sc/st candidates 
-----------2
sorry 
you cant appear for exam


Welcome dear student
 Have you scored 75 percent or above in your HSC board exam 
1.yes 
 2.no 
 3.more than 65 percent but sc/st candidates 
-----------3
yes u can appear for your exam


Welcome dear student
 Have you scored 75 percent or above in your HSC board exam 
1.yes 
 2.no 
 3.more than 65 percent but sc/st candidates 
-----------6
 it seems like something went wrong

Welcome dear student
 Have you scored 75 percent or above in your HSC board exam 
1.yes 
 2.no 
 3.more than 65 percent but sc/st candidates 
-----------1
yes u can appear for your exam
Are you a PCM Student
1.Yes
2.No2
You cant appear for JEE exam

Welcome dear student
 Have you scored 75 percent or above in your HSC board exam 
1.yes 
 2.no 
 3.more than 65 percent but sc/st candidates 
-----------1
yes u can appear for your exam
Are you a PCM Student
1.Yes
2.No1
yes you can appear for  JEE  exam





Implementation
This project is published on google for easy access to code.
Link:https://github.com/Tejas-web72/Project-using-C-Language/blob/abdf7caa359e1e499851498b42eb61ebe8955a6c/Project%20using%20C%20Language



Conclusion
This project successfully demonstrates fundamental programming concepts in C.It will help students to  know whether they are eligible for JEE exam or not.This project will also ensure the clarity of students.This project will be helpful for them.





