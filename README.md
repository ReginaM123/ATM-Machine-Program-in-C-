# ATM-Machine-Program-in-C-
ATM Machine program in C++ that allows a user to: ✅ Check balance ✅ Withdraw money ✅ Deposit money ✅ Exit
#include <iostream>
using namespace std;

int main() {
    int pin = 1234;
    int enteredPin;
    int choice;
    double balance = 5000.00;
    double amount;

    cout << "=============================\n";
    cout << "   Welcome to Simple ATM\n";
    cout << "=============================\n";

    cout << "Enter your PIN: ";
    cin >> enteredPin;

    if (enteredPin != pin) {
        cout << "Incorrect PIN. Access denied.\n";
        return 0;
    }

    do {
        cout << "\n----- ATM MENU -----\n";
        cout << "1. Check Balance\n";
        cout << "2. Withdraw Money\n";
        cout << "3. Deposit Money\n";
        cout << "4. Exit\n";
        cout << "Enter your choice: ";
        cin >> choice;

        switch (choice) {
            case 1:
                cout << "Your current balance is: M" << balance << endl;
                break;

            case 2:
                cout << "Enter amount to withdraw: M";
                cin >> amount;

                if (amount > balance) {
                    cout << "Insufficient balance.\n";
                } else if (amount <= 0) {
                    cout << "Invalid amount.\n";
                } else {
                    balance -= amount;
                    cout << "Please collect your cash.\n";
                    cout << "New balance: M" << balance << endl;
                }
                break;

            case 3:
                cout << "Enter amount to deposit: M";
                cin >> amount;

                if (amount <= 0) {
                    cout << "Invalid amount.\n";
                } else {
                    balance += amount;
                    cout << "Deposit successful.\n";
                    cout << "New balance: M" << balance << endl;
                }
                break;

            case 4:
                cout << "Thank you for using the ATM. Goodbye!\n";
                break;

            default:
                cout << "Invalid choice. Try again.\n";
        }

    } while (choice != 4);

    return 0;
}
