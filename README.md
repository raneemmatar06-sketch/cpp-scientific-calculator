# cpp-scientific-calculator
A console-based scientific calculator built in C++.
[Helloworld.cpp](https://github.com/user-attachments/files/36098957/Helloworld.cpp)
#include <iostream>
#include <cmath>
#include <windows.h>
#include <limits>
using namespace std;

void show_calculator()
{
    
  
    cout << "  _____________________ " << endl;
    cout << " |      scientific     |" << endl;
    cout << " |      calculator     |" << endl;
    cout << " |  _________________  |" << endl;
    cout << " | |              0. | |" << endl;
    cout << " | |_________________| |" << endl;
    cout << " |  _________________  |" << endl;
    cout << " | | s  | c | t |  L | |" << endl;
    cout << " | |sin |cos|tan| log| |" << endl;
    cout << " | |____|___|___|____| |" << endl;
    cout << " | | m  |   p   |  l | |" << endl;
    cout << " | |mod | power | ln | |" << endl;
    cout << " | |____|_______|____| |" << endl;
    cout << " |  ___ ___ ___   ___  |" << endl;
    cout << " | | 7 | 8 | 9 | | + | |" << endl;
    cout << " | |___|___|___| |___| |" << endl;
    cout << " | | 4 | 5 | 6 | | - | |" << endl;
    cout << " | |___|___|___| |___| |" << endl;
    cout << " | | 1 | 2 | 3 | | x | |" << endl;
    cout << " | |___|___|___| |___| |" << endl;
    cout << " | | . | 0 | = | | / | |" << endl;
    cout << " | |___|___|___|_|___| |" << endl;
    cout << " | |   k    |    .   | |" << endl;
    cout << " | |_clear__|__close_| |" << endl;
    cout << " |_____________________|" << endl;

} 

void display_output(double answer)

{

    cout << "  _____________________ " << endl;
    cout << " |      scientific     |" << endl;
    cout << " |      calculator     |" << endl;
    cout << " |  _________________  |" << endl;
    cout << " | |     CURRENT     | |" << endl;
    cout << " | |    OUTPUT IS:   | |" << endl;
    cout<< "\t"<<answer<<endl;
    cout << " | |_________________| |" << endl;
    cout << " |  _________________  |" << endl;
    cout << " | | s  | c | t |  L | |" << endl;
    cout << " | |sin |cos|tan| log| |" << endl;
    cout << " | |____|___|___|____| |" << endl;
    cout << " | | m  |   p   |  l | |" << endl;
    cout << " | |mod | power | ln | |" << endl;
    cout << " | |____|_______|____| |" << endl;
    cout << " |  ___ ___ ___   ___  |" << endl;
    cout << " | | 7 | 8 | 9 | | + | |" << endl;
    cout << " | |___|___|___| |___| |" << endl;
    cout << " | | 4 | 5 | 6 | | - | |" << endl;
    cout << " | |___|___|___| |___| |" << endl;
    cout << " | | 1 | 2 | 3 | | x | |" << endl;
    cout << " | |___|___|___| |___| |" << endl;
    cout << " | | . | 0 | = | | / | |" << endl;
    cout << " | |___|___|___|_|___| |" << endl;
    cout << " | |   k    |    .   | |" << endl;
    cout << " | |_clear__|__close_| |" << endl;
    cout << " |_____________________|" << endl;

}

         
int main()
{
    string operation;
   double number1=0, number2=0 ,answer=0;
   char input = '\n';
   bool converter = 0;
show_calculator();

   while (true)
     {
            
           
            if (converter == 1){
            
             display_output(answer);
             cout << "Enter operation (+, -, *, /, m, p, s, c, t, l, L, =, k, .): ";
            cin >> input;
                if (input == '+' || input == '-' || input == '*' || input == '/' || input == 'm' || input == 'p')
            {
            number1 = answer;
                cout <<"Enter number 2: ";
                cin >>number2;
            }
            else if (input == 's' || input == 'c' || input == 't' || input == 'l' || input == 'L')
            {
                number1 = answer;
              
            }
           
            else 
            {
                number1 = 0;
            }
            
            }

            else{
             cout << "Enter operation (+, -, *, /, m, p, s, c, t, l, L, =, k, .): ";
            cin >> input;
            if (input == '+' || input == '-' || input == '*' || input == '/' || input == 'm' || input == 'p')
            {

                cout <<"Enter number 1: ";
                cin >>number1;

                cout <<"Enter number 2: ";
                cin >>number2;
            }
            else if (input == 's' || input == 'c' || input == 't' || input == 'l' || input == 'L')
            {
                cout <<"Enter number 1: ";
                cin >>number1;
                number2 = 0;
            }
            else if (input == '=')
            {
                display_output(answer);
            }
            else if (input == 'k')
            {
                answer = 0;
            
            }
            else if (input == '.')
            {
                cout << "Exiting the calculator." << endl;
                break;
            }
            else
            {
                cout << "Invalid input. Please try again." << endl;
                continue;
            }

            converter = 1;
        }
    
          switch(input)
        {
        case '+':
            answer = number1 + number2;
            break;
        case '-':
            answer = number1 - number2;
            break;
        case '*':
            answer = number1 * number2;
            break;
        case '/':
            answer = number1 / number2;
            break;
        case 'm':
            answer =   int(number1)  % int(number2);
            break;
        case 'L':
            answer = log(number1);
            break;
        case 'S':
            answer = number1 * number1;
            break;
        case 'p':
            answer = pow(number1,number2);
            break;
        case 's':
            answer = sin(number1);
            break;
        case 'c':
            answer = cos(number1);
            break;
        case 't':
            answer = tan(number1);
            break;
        case 'k':
            converter = 0;
            answer = 0;
             display_output(answer);
            break;
        case '.':
        cout << "Exiting the calculator." << endl;
            break;
        default:
            cout<<"~~~~You Entered Invalid Value!~~~~ "<<endl;
        }
    }   system("cls");
display_output(answer);
  
    return 0;
}
