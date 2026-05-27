using System;

class Program
{
    static void Main()
    {
        Console.WriteLine("==================================================");
        Console.WriteLine("          PROBLEMA 1: TESTE DE MESA               ");
        Console.WriteLine("==================================================\n");

        // --- Identificadores / Variáveis ---
        int a = 10;
        int b = 20;
        int c;
        int[] v = new int[5]; // Vetor 'v' que usaremos para a posição/índice
        int i = 3;            // 'i' é o índice (v[3])

        // --- Iterações e Operadores ---
        
        // Linha 1 do teste: c = (a + b) / 2
        c = (a + b) / 2;   // (10 + 20) / 2 = 15
        Console.WriteLine($"Iteração 1 -> Valor de c: {c}");

        // Linha 2 do teste: c = c - 40
        c = c - 40;        // 15 - 40 = -25
        Console.WriteLine($"Iteração 2 -> Novo valor de c: {c}");

        // Linha 3 do teste: v[i] = a + b + c
        v[i] = a + b + c;  // 10 + 20 + (-25) = 5
        Console.WriteLine($"Iteração 3 -> Vetor v[{i}] recebeu: {v[i]}");

        // --- VetorWrite Tela (Resultado Final) ---
        Console.WriteLine("\n--------------------------------------------------");
        Console.WriteLine("SAÍDA NA TELA (PRINT TELA):");
        Console.WriteLine($"a = {a}");
        Console.WriteLine($"b = {b}");
        Console.WriteLine($"c = {c}");
        Console.WriteLine($"v[{i}] = {v[i]}");
        Console.WriteLine("==================================================");

        // Impede que o terminal do Visual Studio feche sozinho
        Console.WriteLine("\nPressione qualquer tecla para sair...");
        Console.ReadKey();
    }
}
