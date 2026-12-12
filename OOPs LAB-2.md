# **OOPs LAB-2**



##### **NAME: Md Shahid Iqubal**

##### **Roll No.: 25124061**







###### Q1. Write a function that takes two integers by reference and returns the larger one. Also,

###### update both variables by adding 1.



\#include<bits/stdc++.h>

using namespace std;



int compTwo(int\& a, int\& b ){

&#x20;   if (a>b){

&#x20;       b++;

&#x20;       return a++;

&#x20;   }

&#x20;   else {

&#x20;       a++;

&#x20;       return b++;

&#x20;   }

}

int main(){

&#x20;   int a,b;

&#x20;   cout<<"enter a and b"<<endl;

&#x20;   cin>>a>>b;

&#x20;   cout<<"large no. is : "<<compTwo(a,b)<<endl;

&#x20;   cout<<" updated value . a:"<<a<<" b:"<<b;



&#x20;   return 0;

}



###### Q2. Write a function that takes multiple variables by reference and updates their values based

###### on user input.



\#include<bits/stdc++.h>

using namespace std;



void updateVal(int\& x,int\& y,int\& z){

&#x20;   cout<<"update a: ";

&#x20;   cin>>x;

&#x20;   cout<<"update b: ";

&#x20;   cin>>y;

&#x20;   cout<<"update c: ";

&#x20;   cin>>z;



}

int main(){

&#x20;   int a,b,c;

&#x20;   cout<<"Enter the a,b,c :"<<endl;

&#x20;   cin>>a>>b>>c;

&#x20;   cout<<"current value of a:b:c is "<<a<<":"<<b<<":"<<c<<endl;

&#x20;   updateVal(a,b,c);

&#x20;   cout<<"updated value of a:b:c is "<<a<<":"<<b<<":"<<c<<endl;

&#x20;   return 0;

}



###### Q3. Write a function that adds a number to a vector passed by reference.



\#include<bits/stdc++.h>

using namespace std;



void passVEC(vector<int>\&vt , int num){

&#x20;   vt.push\_back(num);

}



int main(){

&#x20;   vector<int>vt={1,2,3,4,5,6};

&#x20;   cout<<"initial vector element: "<<endl;

&#x20;   for(auto val:vt){

&#x20;       cout<<val<<" , ";

&#x20;   }

&#x20;   cout<<endl;



&#x20;   passVEC(vt,11);

&#x20;   passVEC(vt,11);



&#x20;   cout<<"final vector element: "<<endl;

&#x20;   for(auto val:vt){

&#x20;       cout<<val<<" , ";

&#x20;   }



&#x20;   return 0;

}

###### 

###### Q4. Write a function that takes two integers by value and returns quotient and remainder via

###### reference parameters.



\#include<bits/stdc++.h>

using namespace std;



void returnMe(int a, int b,int\& q, int\& rem){

&#x20;   if (b==0) cout<<"ERROR ,b can't be 0"<<endl;

&#x20;   q=a/b;

&#x20;   rem=a%b;

}



int main(){

&#x20;   int a,b;

&#x20;   cout<<"enter a and b: "<<endl;

&#x20;   cin>>a>>b;

&#x20;   int q=0, rem=0;

&#x20;   returnMe(a,b,q,rem);

&#x20;   cout<<"quotient: "<<q<<endl;

&#x20;   cout<<"remainder: "<<rem<<endl;

&#x20;   return 0;

}



###### Q5. Write a program to sum the series 1/1! + 4/2! + 27/3!.................................



\#include<bits/stdc++.h>

using namespace std;



double factSum(float a){

&#x20;   float res=1;

&#x20;   double sum=0;

&#x20;   int i=1;

&#x20;   while(i<=a){

&#x20;       res\*=i;

&#x20;       sum+=pow(i,i)/res;

&#x20;       i+=1;

&#x20;   }

&#x20;   return sum;

}



int main(){

&#x20;   int n;

&#x20;   cout<<" no. of term: ";

&#x20;   cin>>n;



&#x20;   double result=factSum(n);



&#x20;   if (n > 0) {

&#x20;       cout << "The sum of the series up to " << n << " terms is: " << result << endl;

&#x20;   }

}



###### Q6. Write a program to calculate simple interest. Suppose the customer is a senior citizen. He

###### is being offered 12% rate of interest for all other customer, the ROI is 10%.



\#include<bits/stdc++.h>

using namespace std;



int main(){

&#x20;   int n;

&#x20;   cout<<" if customer senior citizen press 1 , if not press 2 : ";

&#x20;   cin>>n;

&#x20;   double amt;

&#x20;   cout<<"enter the amount of money :";

&#x20;   cin>>amt;



&#x20;   double si=0;



&#x20;   if (n!=1 \&\& n!=2){

&#x20;       cout<<"invalid";

&#x20;       return 0;

&#x20;   }

&#x20;   else if (n==1){

&#x20;       si=amt\*12/100;

&#x20;   }

&#x20;   else{

&#x20;       si=amt\*10/100;

&#x20;   }



&#x20;   cout<<"simple interest :"<<si;

&#x20;   return 0;

}



###### Q7. Write an inline function that calculates the power of a number with a default exponent of

###### 2 (square). For example, power(3) returns 9, and power(2, 3) returns 8.



\#include<bits/stdc++.h>

using namespace std;



inline long long power(int base, int exp = 2) {

&#x20;   long long res = 1;

&#x20;   for(int i = 1; i <= exp; i++) {

&#x20;       res \*= base;

&#x20;   }

&#x20;   return res;

}



int main(){

&#x20;   int num, p;

&#x20;   cout << "Enter a number to square: ";

&#x20;   cin >> num;

&#x20;   cout << num << "^2 = " << power(num) << endl;

&#x20;   cout << "Enter a base number: ";

&#x20;   cin >> num;

&#x20;   cout << "Enter an exponent: ";

&#x20;   cin >> p;

&#x20;   cout << num << "^" << p << " = " << power(num, p) << endl;



&#x20;   return 0;

}



###### Q8. Write overloaded versions of the function multiply() to: Multiply two integers, Multiply a

###### float and an integer (any order), Multiply two doubles.



\#include <bits/stdc++.h>

using namespace std;

int multiply(int a, int b) {

&#x20; return a \* b;

}

float multiply(float a, int b) {

&#x20; return a \* b;

}

float multiply(int a, float b) {

&#x20; return a \* b;

}

double multiply(double a, double b) {

&#x20; return a \* b;

}



int main() {

&#x20; cout << "5\*4=" << multiply(5, 4) << endl;

&#x20; cout << "3.5f\*2=" << multiply(3.5f, 2) << endl;

&#x20; cout << "4\*2.5f=" << multiply(4, 2.5f) << endl;

&#x20; cout << "2.2\*3.3=" << multiply(2.2, 3.3) << endl;



&#x20; return 0;

}



###### Q9. Write overloaded version of the function compare () to, compare two integers, compare

###### two strings, and compare two characters.



\#include <bits/stdc++.h>

using namespace std;



bool compare(int a, int b) {

&#x20; return a == b;

}



bool compare(char a, char b) {

&#x20; return a == b;

}



bool compare(const string\& a, const string\& b) {

&#x20; return a == b;

}



int main() {

&#x20;

&#x20; cout << "Compare 10 and 11: " << compare(10, 11) << endl;

&#x20; cout << "Compare A and Z: " << compare('A', 'Z') << endl;

&#x20; cout << "Compare hello and shahid): " << compare("hello", "shahid") << endl;



&#x20; return 0;

}



###### Q10. Write overloaded version of the function reverse () to, reverse an integer, reverse a string,

###### and reverse a float.



\#include <bits/stdc++.h>

using namespace std;



int reverse(int n) {

&#x20; int rev = 0;

&#x20; while (n != 0) {

&#x20;   rev = rev \* 10 + n % 10;

&#x20;   n /= 10;

&#x20; }

&#x20; return rev;

}



string reverse(string s) {

&#x20; string rev = "";

&#x20; for (int i = s.length() - 1; i >= 0; i--) {

&#x20;   rev += s\[i];

&#x20; }

&#x20; return rev;

}



float reverse(float f) {

&#x20; string s = to\_string(f);

&#x20; s.erase(s.find\_last\_not\_of('0') + 1, string::npos);

&#x20; if (s.back() == '.') s.pop\_back();

&#x20; return stof(reverse(s));

}



int main() {

&#x20; cout << "Reverse 1234: " << reverse(1234) << endl;

&#x20; cout << "Reverse shahid: " << reverse("shahid") << endl;

&#x20; cout << "Reverse 12.34: " << reverse(12.34f) << endl;



&#x20; return 0;

}

