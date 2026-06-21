# Library_management_system
#include <iostream>
#include <fstream>
#include <string>
using namespace std;

class Book
{
public:
    int id;
    string title;
    string author;
    bool issued;
};

class Library
{
    Book books[100];
    int count;

public:
    Library()
    {
        count = 0;
        loadFromFile();
    }

    void addBook()
    {
        cout << "\nEnter Book ID: ";
        cin >> books[count].id;
        cin.ignore();

        cout << "Enter Title: ";
        getline(cin, books[count].title);

        cout << "Enter Author: ";
        getline(cin, books[count].author);

        books[count].issued = false;
        count++;

        saveToFile();
        cout << "\nBook Added Successfully!\n";
    }

    void displayBooks()
    {
        if (count == 0)
        {
            cout << "\nNo Books Available!\n";
            return;
        }

        cout << "\n----- BOOK LIST -----\n";

        for (int i = 0; i < count; i++)
        {
            cout << "\nBook ID : " << books[i].id;
            cout << "\nTitle   : " << books[i].title;
            cout << "\nAuthor  : " << books[i].author;
            cout << "\nStatus  : "
                 << (books[i].issued ? "Issued" : "Available");
            cout << "\n---------------------\n";
        }
    }

    void issueBook()
    {
        int id;
        cout << "\nEnter Book ID to Issue: ";
        cin >> id;

        for (int i = 0; i < count; i++)
        {
            if (books[i].id == id)
            {
                if (!books[i].issued)
                {
                    books[i].issued = true;
                    saveToFile();
                    cout << "\nBook Issued Successfully!\n";
                }
                else
                {
                    cout << "\nBook Already Issued!\n";
                }
                return;
            }
        }

        cout << "\nBook Not Found!\n";
    }

    void returnBook()
    {
        int id;
        cout << "\nEnter Book ID to Return: ";

        
