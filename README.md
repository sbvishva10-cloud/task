#include <iostream>
#include <string>
using namespace std;

int main()
{
    string password;
    cout << "Enter Password: ";
    cin >> password;
    if (password.length() >= 8)
    {
        cout << "Password is Acceptable";
    }
    else
    {
        cout << "Password is Not Acceptable";
    }
}

#include <iostream>
using namespace std;

int main()
{
    float temp;
    cout << "Enter Temperature: ";
    cin >> temp;
    if (temp < 20)
        cout << "Low Temperature";
    else if (temp <= 35)
        cout << "Normal Temperature";
    else
        cout << "High Temperature";
}

#include <iostream>
using namespace std;

int main()
{
    int level;
    cout << "Enter Water Level (%): ";
    cin >> level;
    if (level < 20)
        cout << "Low";
    else if (level <= 80)
        cout << "Normal";
    else
        cout << "Tank Almost Full";
}

#include <iostream>
using namespace std;

int main()
{
    float temp;
    cout << "Enter Room Temperature: ";
    cin >> temp;
    if (temp > 30)
        cout << "Fan ON";
    else
        cout << "Fan OFF";
}

#include <iostream>
using namespace std;

int main()
{
    float temp, pressure;
    cout << "Enter Temperature: ";
    cin >> temp;
    cout << "Enter Pressure: ";
    cin >> pressure;
    if (temp > 50 || pressure > 100)
        cout << "Machine OFF";
    else
        cout << "Machine ON";
}

#include <iostream>
using namespace std;
int main()
{
    int n;
    cout << "Enter Number (0-3): ";
    cin >> n;
    switch(n)
    {
        case 0:
            cout << "All LEDs OFF";
            break;
        case 1:
            cout << "LED 1 ON";
            break;
        case 2:
            cout << "LED 2 ON";
            break;
        case 3:
            cout << "Both LEDs ON";
            break;
        default:
            cout << "Invalid Number";
    }
}

#include <iostream>
using namespace std;
int main()
{
    float basic, hra, da, gross;
    cout << "Enter Basic Salary: ";
    cin >> basic;
    hra = basic * 20 / 100;
    da = basic * 10 / 100;
    gross = basic + hra + da;
    cout << "HRA = " << hra << endl;
    cout << "DA = " << da << endl;
}
    cout << "Gross Salary = " << gross;
}
