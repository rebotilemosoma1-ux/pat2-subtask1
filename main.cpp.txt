#include <iostream>
#include <string>

using namespace std;

int main()
{
    string message;
    string morse[26] =
    {
        ".-", "-...", "-.-.", "-..", ".", "..-.",
        "--.", "....", "..", ".---", "-.-", ".-..",
        "--", "-.", "---", ".--.", "--.-", ".-.",
        "...", "-", "..-", "...-", ".--", "-..-",
        "-.--", "--.."
    };

    cout << "Enter a message in English: ";
    getline(cin, message);

    string fullMorse = "";

    cout << "\nOutput Morse code:\n";

    for (int i = 0; i < message.length(); i++)
    {
        string letter = "";

        if (message[i] >= 'a' && message[i] <= 'z')
        {
            message[i] = message[i] - 32;
        }

        if (message[i] >= 'A' && message[i] <= 'Z')
        {
            int position = message[i] - 'A';

            letter = morse[position];

            cout << message[i] << ": " << letter << endl;

            fullMorse = fullMorse + letter + "   ";
        }
    }

    cout << "\nFull Morse code with spaces:\n";
    cout << fullMorse;

    return 0;
}