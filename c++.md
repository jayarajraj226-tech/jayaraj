nested loop:
\_\_\_\_\_\_\_\_\_\_\_\_\_

1. program:
   int main(){

int n;

cin>>n;

for(int i=0;i<n;i++){

for(int j=0;j<n;j++{

cout<<"\* ";

}

cout<<endl;

}

}

2\) program:

\_\_\_\_\_\_\_\_\_\_\_\_\_\_

int n;

cin>>n;

for(int i=0;i<n;i++){

for(int j=0;j<=i;j++){

cout<<"\* ";

}

cout<<endl;

}

}

3)program:
\_\_\_\_\_\_\_\_\_\_\_\_\_\_

int n;

cin>>n;

for(int i=0;i<n;i++){

for(int j=n;j>i;j--){

cout<<"\* ";

}

cout<<endl;

}

}
4)program:

for(int i=1;i<=n;i++){

for(int space=1;space<=n-i-1;space++)

cout<<" ";

for(int j=1;j<=2\*i;j++){

if(j==0||j=2\*i)

cout<<"\*";

else

cout<<" ";

}cout<<endl; 

for(int i=n-2;i>=1;i--){

for(int space=1;space<=n-i-1;space++)

cout<<" ";

for(int j=1;j<=2\*i;j++)

if(j==0||j==2\*i)

cout<<"\*";

else

cout<<" ";

}

cout<<endl;

}

}

output:

&nbsp;   \*

&nbsp;  \* \*

&nbsp; \*   \*

&nbsp;\*     \*

\*       \*

&nbsp;\*     \*

&nbsp; \*   \*

&nbsp;  \* \*

&nbsp;   \*
\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

4)program:

\#include <iostream>

using namespace std;



int main() {

&nbsp;   int n;

&nbsp;   cout << "Enter number of rows: ";

&nbsp;   cin >> n;



&nbsp;   for (int i = 1; i <= n; ++i) {

&nbsp;       int stars = 2 \* i - 1;  // produces odd counts: 1,3,5,...

&nbsp;       for (int j = 0; j < stars; ++j) {

&nbsp;           cout << '\*';

&nbsp;       }

&nbsp;       cout << '\\n';

&nbsp;   }



&nbsp;   return 0;

}



