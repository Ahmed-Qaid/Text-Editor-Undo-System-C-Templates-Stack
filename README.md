# Text-Editor-Undo-System-C-Templates-Stack

#include <iostream>

#include <string>
#include "stack.h"

using namespace std;
                                    
int main() {
				
	string sntnc;
	Stack<string> *stack = new Stack<string>;
	int choice;
	while(choice != 4){
		
		cout << "--- TEXT EDITOR SIMULATION ---" << endl ;
		cout << "1. Write a new sentence" << endl;
		cout << "2. Undo last sentence" << endl;
		cout << "3. Show last  sentence" << endl;
		cout << "4. Exit" << endl;
		cout << "Choose:  ";
		cin >> choice;
		cin.ignore();
		
		switch(choice){
			case 1: 
				cout << "enter a new sentence:  ";
				getline(cin, sntnc);
				stack->push(sntnc);
				cout << "sentence added !" << endl;
			break ;
			case 2:
				cout << "Last sentence removed: ''" << stack->top() <<"''" << endl;
				stack->pop();
			break;
			case 3:
				 cout << "Last sentence: " << stack->top() << endl;
		    break;
		    case 4:
		    	cout << "Exiting ..." << endl;
			break;
			default:
				cout << "Please choose one of the choices between number 1 - 4" << endl;
			break;
		}
		
	}
	
	delete stack;
    return 0;
}
