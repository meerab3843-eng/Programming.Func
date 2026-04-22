#include <iostream>
#include <fstream>
using namespace std;

void inputArray(int arr[], int size);
void displayArray(int arr[], int size);
int calculateSum(int arr[], int size);
void writeToFile(int arr[], int size);
void readFromFile(int arr[], int size);

int main() {
    const int SIZE = 10;
    int arr[SIZE];

    inputArray(arr, SIZE);

    cout << "\nArray Elements are:\n";
    displayArray(arr, SIZE);

    int sum = calculateSum(arr, SIZE);
    cout << "\nSum of array elements = " << sum << endl;

    writeToFile(arr, SIZE);

    cout << "\nReading data from file:\n";
    readFromFile(arr, SIZE);

    return 0;
}

void inputArray(int arr[], int size) {
    cout << "Enter " << size << " elements:\n";
    for(int i = 0; i < size; i++) {
        cout << "Element " << i + 1 << ": ";
        cin >> arr[i];
    }
}

void displayArray(int arr[], int size) {
    for(int i = 0; i < size; i++) {
        cout << arr[i] << " ";
    }
    cout << endl;
}

int calculateSum(int arr[], int size) {
    int sum = 0;
    for(int i = 0; i < size; i++) {
        sum += arr[i];
    }
    return sum;
}

void writeToFile(int arr[], int size) {
    ofstream outFile("array.txt");

    if(!outFile) {
        cout << "Error opening file for writing!\n";
        return;
    }

    for(int i = 0; i < size; i++) {
        outFile << arr[i] << " ";
    }

    outFile.close();
    cout << "\nData successfully written to file.\n";
}

void readFromFile(int arr[], int size) {
    ifstream inFile("array.txt");

    if(!inFile) {
        cout << "Error opening file for reading!\n";
        return;
    }

    for(int i = 0; i < size; i++) {
        inFile >> arr[i];
    }

    inFile.close();

    cout << "Data read from file:\n";
    displayArray(arr, size);
}
