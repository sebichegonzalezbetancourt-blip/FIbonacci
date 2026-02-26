import java.util.Scanner;
import java.util.ArrayList;

public class Fibonacci {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        boolean continuar = true;
        ArrayList<Integer> RespuestasCalculadas = new ArrayList<>();
        
        System.out.println("\n==========================================");
        System.out.println("=== Calculo de Series de Fibonacci ======");
        System.out.println("========================================");
        
        while (true) {
            System.out.print("Ingrese la posición del término de Fibonacci (0 para salir): ");
            int n = scanner.nextInt();
            
            if (n == 0) {
                break;
            }
            
            if (n < 0) {
                System.out.println("Por favor, ingrese un número mayor a 0.\n");
                continue;
            }
            
             
            int[] fibonacci = new int[n];
            fibonacci[0] = 1;
            if (n > 1) {
                fibonacci[1] = 1;
            }
            
            for (int i = 2; i < n; i++) {
                fibonacci[i] = fibonacci[i - 1] + fibonacci[i - 2];
            }
        
            int terminoActual = fibonacci[n - 1];
            RespuestasCalculadas.add(terminoActual);
        
            System.out.println("El término " + n + " de la serie de Fibonacci es: " + terminoActual);
            System.out.println();
        }
        
        // Imprimir todos los calculos del fibonacci
        System.out.println("=== Términos que calculaste durante esta sesión ===");
        for (int i = 0; i < RespuestasCalculadas.size(); i++) {
            System.out.println("Cálculo " + (i + 1) + ": " + RespuestasCalculadas.get(i));
        }
        System.out.println("\nbai bai");
        
        scanner.close();
    }
}
