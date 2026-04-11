#include <iostream> // Esto sirve para poder imprimir cosas en la pantalla
using namespace std; // Así no tengo que escribir std:: cada vez

// Esta función intercambia dos números usando punteros
void intercambiar(int *a, int *b) {
    int temp = *a;     // Guardo el valor de 'a' para no perderlo
    *a = *b;           // Le pongo a 'a' el valor de 'b'
    *b = temp;         // Ahora 'b' toma el valor que tenía 'a'
}

int main() {

    // -------------------------------
    // 1. Dirección y contenido de un puntero
    // -------------------------------

    int numero = 10;        // Creo una variable y le doy el valor 10
    int *puntero = &numero; // Aquí hago que el puntero apunte a 'numero'

    cout << "Valor de numero: " << numero << endl; // Muestro el valor normal
    cout << "Direccion de numero: " << &numero << endl; // Muestro dónde está guardado en memoria
    cout << "Valor usando el puntero: " << *puntero << endl; // Uso el puntero para ver el valor
    cout << "Direccion guardada en el puntero: " << puntero << endl; // Muestro la dirección que guarda el puntero

    // -------------------------------
    // 2. Intercambio de valores usando punteros
    // -------------------------------

    int x = 5; // Le doy a x el valor 5
    int y = 8; // Le doy a y el valor 8

    cout << "\nAntes del intercambio:" << endl;
    cout << "x = " << x << ", y = " << y << endl; // Muestro cómo están antes

    intercambiar(&x, &y); // Llamo la función mandando sus direcciones

    cout << "Despues del intercambio:" << endl;
    cout << "x = " << x << ", y = " << y << endl; // Aquí ya deberían estar cambiados

    // -------------------------------
    // 3. Modificar una variable a través de un puntero
    // -------------------------------

    int valor = 20;         // Creo una variable con valor 20
    int *ptr = &valor;      // El puntero apunta a esa variable

    cout << "\nValor original: " << valor << endl; // Muestro el valor antes de cambiarlo

    *ptr = 50; // Cambio el valor usando el puntero (sin tocar la variable directamente)

    cout << "Valor modificado a traves del puntero: " << valor << endl; // Muestro el nuevo valor

    return 0; // Fin del programa
}
