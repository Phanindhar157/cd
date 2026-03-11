1. Implementation of Lexical Analyzer Using Flex
%{
#include<stdio.h>
%}

%%

int|float|char|if|else|while|for   {printf("Keyword\n");}

[a-zA-Z][a-zA-Z0-9]*   {printf("Identifier\n");}

[0-9]+                 {printf("Number\n");}

[+\-*/=]               {printf("Operator\n");}

[;(),{}]               {printf("Special Symbol\n");}

%%

int main()
{
yylex();
return 0;
}

int yywrap(){ return 1; }
2. Flex Program to Check Vowel or Not
%{
#include<stdio.h>
%}

%%

[aAeEiIoOuU] {printf("Vowel\n");}

[a-zA-Z] {printf("Consonant\n");}

.|\n ;

%%

int main()
{
yylex();
return 0;
}

int yywrap(){ return 1; }
3. Flex Program to Count Number of Words
%{
#include<stdio.h>
int w=0;
%}

%%

[^ \t\n]+ {w++;}

%%

int main()
{
yylex();
printf("Words=%d",w);
return 0;
}

int yywrap(){ return 1; }
4. Flex Program to Count Characters
%{
#include<stdio.h>
int c=0;
%}

%%

.|\n {c++;}

%%

int main()
{
yylex();
printf("Characters=%d",c);
return 0;
}

int yywrap(){ return 1; }
5. Flex Program to Count Uppercase and Lowercase Letters
%{
#include<stdio.h>
int u=0,l=0;
%}

%%

[A-Z] {u++;}

[a-z] {l++;}

.|\n ;

%%

int main()
{
yylex();
printf("Upper=%d\nLower=%d",u,l);
return 0;
}

int yywrap(){ return 1; }
6. Flex Program to Check Identifier
%{
#include<stdio.h>
%}

%%

[a-zA-Z_][a-zA-Z0-9_]* {printf("Valid Identifier\n");}

.|\n ;

%%

int main()
{
yylex();
return 0;
}

int yywrap(){ return 1; }
7. Calculator Using Flex and Bison

Functions: / , * , TAN , ATAN , TANH

calc.l
%{
#include "y.tab.h"
%}

%%

[0-9]+ {yylval=atoi(yytext); return NUMBER;}

"tan" {return TAN;}
"atan" {return ATAN;}
"tanh" {return TANH;}

[ \t] ;

\n return 0;

. return yytext[0];

%%

int yywrap(){return 1;}
calc.y
%{
#include<stdio.h>
#include<math.h>
%}

%token NUMBER TAN ATAN TANH

%%

E: E '*' E {printf("%f\n",$1*$3);}
 | E '/' E {printf("%f\n",$1/$3);}
 | TAN '(' E ')' {printf("%f\n",tan($3));}
 | ATAN '(' E ')' {printf("%f\n",atan($3));}
 | TANH '(' E ')' {printf("%f\n",tanh($3));}
 | NUMBER {$$=$1;}
 ;

%%

int main(){yyparse();}
int yyerror(){printf("Error");}
8. Calculator Using Flex and Bison

Functions: / , - , POW , EXP

calc2.l
%{
#include "y.tab.h"
%}

%%

[0-9]+ {yylval=atoi(yytext); return NUMBER;}

"pow" {return POW;}
"exp" {return EXP;}

[ \t] ;

\n return 0;

. return yytext[0];

%%

int yywrap(){return 1;}
calc2.y
%{
#include<stdio.h>
#include<math.h>
%}

%token NUMBER POW EXP

%%

E: E '-' E {printf("%f\n",$1-$3);}
 | E '/' E {printf("%f\n",$1/$3);}
 | POW '(' E ',' E ')' {printf("%f\n",pow($3,$5));}
 | EXP '(' E ')' {printf("%f\n",exp($3));}
 | NUMBER {$$=$1;}
 ;

%%

int main(){yyparse();}
int yyerror(){printf("Error");}

.\win_bison -d calc.y
.\win_flex calc.l
gcc calc.tab.c lex.yy.c -o calc
.\calc

.\win_flex test.l
gcc lex.yy.c -o test
.\test
