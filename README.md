C++
#include <iostream>
#include <vector>
#include <cctype> // Necesaria para tolower

using namespace std;

// Función contarVocales proporcionada (asumiendo su implementación estándar)
int contarVocales(const vector<char>& v) {
    int contador = 0;
    for (char c : v) {
        char minuscula = tolower(c);
        if (minuscula == 'a' || minuscula == 'e' || minuscula == 'i' || minuscula == 'o' || minuscula == 'u') {
            contador++;
        }
    }
    return contador;
}

int main() {
    // 1. Declarar el vector con al menos 10 caracteres
    // Frase inicial: "La Cucara" (9 letras + 1 espacio = 10 caracteres)
    vector<char> letras = {'L', 'a', ' ', 'C', 'u', 'c', 'a', 'r', 'a', 'c'};

    // 2. Impresión tradicional (Orden original)
    cout << "Original: ";
    for (size_t i = 0; i < letras.size(); ++i) {
        cout << letras[i] << " ";
    }
    cout << endl;

    // 3. Imprimir en orden inverso usando índices
    cout << "Inverso: ";
    for (int i = letras.size() - 1; i >= 0; --i) {
        cout << letras[i] << " ";
    }
    cout << endl;

    // 4. Contar vocales iniciales
    int vocalesInicio = contarVocales(letras);
    cout << "Número de vocales: " << vocalesInicio << endl;

    // 5. Modificación (C++ moderno): Convertir a minúsculas usando range-based for
    // Nota: Usamos 'char& c' (referencia) para poder modificar el elemento original del vector
    for (char& c : letras) {
        c = tolower(c); 
    }

    // 6. Impresión moderna (rango) para verificar minúsculas
    cout << "Vector en minusculas: ";
    for (char c : letras) {
        cout << c << " ";
    }
    cout << endl;

    // 7. Usar .push_back() para agregar el resto de la frase ("ha ya no puede caminar")
    // Completamos "La Cucaracha..."
    letras.push_back('h');
    letras.push_back('a');

    // 8. Imprimir el contenido completo del vector extendido
    cout << "Vector Extendido: ";
    for (char c : letras) {
        cout << c << " ";
    }
    cout << endl;

    // 9. Llama de nuevo a contarVocales con el vector completo
    int vocalesFin = contarVocales(letras);
    cout << "Número de vocales en el vector extendido: " << vocalesFin << endl;

    return 0;
}
