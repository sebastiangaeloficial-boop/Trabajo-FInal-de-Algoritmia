# Trabajo-FInal-de-Algoritmia
import java.util.ArrayList;
import java.util.Scanner;

public class SistemaAlbergues {

    // ===================== CLASE FAMILIA =====================
    static class Familia {
        String jefe;          // jefe de hogar
        int integrantes;      // numero de personas
        String emergencia;    // huaico, lluvia, helada, sismo
        int prioridad;        // 3 = ALTA, 2 = MEDIA, 1 = BAJA
        int albergue = -1;    // indice del albergue (-1 = sin albergue)
        int kits = 0;         // kits familiares de alimentos entregados

        Familia(String jefe, int integrantes, String emergencia, int prioridad) {
            this.jefe = jefe;
            this.integrantes = integrantes;
            this.emergencia = emergencia;
            this.prioridad = prioridad;
        }
    }

    // ===================== DATOS =====================
    static Scanner sc = new Scanner(System.in);

    // ArrayList: lista de familias (crece segun se registran)
    static ArrayList<Familia> familias = new ArrayList<>();

    // Arrays: datos fijos de los albergues
    static String[] albergues = {"Coliseo Huancayo", "I.E. Santa Isabel", "Local Comunal El Tambo"};
    static int[] capacidad = {10, 8, 6};   // maximo de personas
    static int[] ocupados = new int[3];    // personas ya ubicadas

    // Viveres segun como calcula INDECI:
    // 1 kit familiar de alimentos = 5 personas durante 10 dias
    static final int PERSONAS_POR_KIT = 5;
    static final int DIAS_POR_KIT = 10;

    // Dias de ayuda: INDECI atiende 15 dias, ampliable a 30
    static int diasAyuda = 15;

    // Stock de kits familiares en el almacen
    static final int STOCK_INICIAL = 12;
    static int stock = STOCK_INICIAL;

    // Variables del backtracking
    static int[] actual;       // asignacion que se esta probando
    static int[] mejor;        // mejor asignacion encontrada
    static int mejorPuntaje;
    static int llamadas;       // cuantas veces se llamo la funcion recursiva

    // ===================== MAIN =====================
    public static void main(String[] args) {
        cargarDatosPrueba();

        int opcion = -1;
        while (opcion != 0) {
            System.out.println("\n===== SISTEMA DE ALBERGUES Y VIVERES - JUNIN =====");
            System.out.println("1. Registrar familia");
            System.out.println("2. Ver familias");
            System.out.println("3. Eliminar familia");
            System.out.println("4. Asignacion simple (orden de llegada)");
            System.out.println("5. Asignacion optimizada (backtracking)");
            System.out.println("6. Reporte");
            System.out.println("7. Cambiar dias de ayuda (actual: " + diasAyuda + ")");
            System.out.println("0. Salir");
            opcion = leerEntero("Opcion: ");

            switch (opcion) {
                case 1: registrarFamilia(); break;
                case 2: listarFamilias(); break;
                case 3: eliminarFamilia(); break;
                case 4: asignacionSimple(); break;
                case 5: asignacionOptimizada(); break;
                case 6: reporte(); break;
                case 7: cambiarDiasAyuda(); break;
                case 0: System.out.println("Fin del programa."); break;
                default: System.out.println("Opcion no valida.");
            }
        }
    }

    // ===================== REGISTRO Y CLASIFICACION =====================
    static void registrarFamilia() {
        System.out.print("Nombre del jefe de hogar: ");
        String jefe = sc.nextLine();

        int integrantes = leerEntero("Numero de integrantes: ");
        while (integrantes <= 0) {
            integrantes = leerEntero("Debe ser mayor a 0. Ingrese de nuevo: ");
        }

        System.out.println("Tipo de emergencia: 1) Huaico  2) Lluvia intensa  3) Helada  4) Sismo");
        int tipo = leerEntero("Elija: ");
        String emergencia;
        switch (tipo) {
            case 1: emergencia = "Huaico"; break;
            case 2: emergencia = "Lluvia intensa"; break;
            case 3: emergencia = "Helada"; break;
            case 4: emergencia = "Sismo"; break;
            default: emergencia = "Otro";
        }

        int vulnerables = leerEntero("Cuantos son ninos, adultos mayores, gestantes o con discapacidad?: ");
        while (vulnerables < 0 || vulnerables > integrantes) {
            vulnerables = leerEntero("Debe estar entre 0 y " + integrantes + ": ");
        }

        int prioridad;
        if (vulnerables >= 2) {
            prioridad = 3;          // ALTA
        } else if (vulnerables == 1) {
            prioridad = 2;          // MEDIA
        } else {
            prioridad = 1;          // BAJA
        }

        familias.add(new Familia(jefe, integrantes, emergencia, prioridad));
        System.out.println("Familia registrada con prioridad " + textoPrioridad(prioridad) + ".");
    }

    static void listarFamilias() {
        if (familias.isEmpty()) {
            System.out.println("No hay familias registradas.");
            return;
        }
        System.out.println("\nN  Jefe de hogar   Integ.  Emergencia      Prioridad  Albergue                 Kits");
        for (int i = 0; i < familias.size(); i++) {
            Familia f = familias.get(i);
            String nombreAlbergue = (f.albergue == -1) ? "Sin albergue" : albergues[f.albergue];
            System.out.printf("%-2d %-15s %-7d %-15s %-10s %-24s %d%n",
                    i + 1, f.jefe, f.integrantes, f.emergencia,
                    textoPrioridad(f.prioridad), nombreAlbergue, f.kits);
        }
    }

    static void eliminarFamilia() {
        listarFamilias();
        if (familias.isEmpty()) {
            return;
        }
        int num = leerEntero("Numero de la familia a eliminar: ");
        if (num < 1 || num > familias.size()) {
            System.out.println("Numero no valido.");
            return;
        }
        Familia eliminada = familias.remove(num - 1);
        limpiarAsignaciones();
        System.out.println("Se elimino a la familia " + eliminada.jefe + ". Vuelva a hacer la asignacion.");
    }

    // ===================== ASIGNACION SIMPLE =====================
    // Recorre las familias en orden de llegada y pone a cada una
    // en el primer albergue con cupo, si alcanza el stock.
    static void asignacionSimple() {
        if (familias.isEmpty()) {
            System.out.println("No hay familias registradas.");
            return;
        }
        limpiarAsignaciones();
        int pasos = 0;
        long inicio = System.nanoTime();

        for (int i = 0; i < familias.size(); i++) {
            Familia f = familias.get(i);
            int kits = kitsNecesarios(f);

            if (kits <= stock) {
                int j = 0;
                boolean asignado = false;
                while (j < albergues.length && !asignado) {
                    pasos++;
                    if (ocupados[j] + f.integrantes <= capacidad[j]) {
                        ocupados[j] += f.integrantes;
                        stock -= kits;
                        f.albergue = j;
                        f.kits = kits;
                        asignado = true;
                    }
                    j++;
                }
            }
        }

        long fin = System.nanoTime();
        System.out.println("\n--- ASIGNACION SIMPLE ---");
        System.out.println("Pasos realizados: " + pasos + " | Tiempo: " + (fin - inicio) + " ns");
        reporte();
    }

    // ===================== ASIGNACION OPTIMIZADA =====================
    // Usa backtracking para probar todas las combinaciones y quedarse
    // con la que suma mas puntos (ver metodo puntos).
    static void asignacionOptimizada() {
        if (familias.isEmpty()) {
            System.out.println("No hay familias registradas.");
            return;
        }
        limpiarAsignaciones();
        int n = familias.size();
        actual = new int[n];
        mejor = new int[n];
        mejorPuntaje = -1;
        llamadas = 0;

        long inicio = System.nanoTime();
        backtracking(0, 0);
        long fin = System.nanoTime();

        // Se aplica la mejor combinacion encontrada
        for (int i = 0; i < n; i++) {
            int j = mejor[i];
            if (j != -1) {
                Familia f = familias.get(i);
                ocupados[j] += f.integrantes;
                stock -= kitsNecesarios(f);
                f.albergue = j;
                f.kits = kitsNecesarios(f);
            }
        }

        System.out.println("\n--- ASIGNACION OPTIMIZADA (BACKTRACKING) ---");
        System.out.println("Llamadas recursivas: " + llamadas + " | Tiempo: " + (fin - inicio) + " ns");
        reporte();
    }

    // Puntos de una familia atendida. Los pesos son tan distintos que
    // ninguna cantidad de familias de un nivel menor iguala a una de nivel mayor
    // (vale mientras haya menos de 100 familias por nivel).
    static int puntos(Familia f) {
        switch (f.prioridad) {
            case 3: return 10000;   // ALTA
            case 2: return 100;     // MEDIA
            default: return 1;      // BAJA
        }
    }

    // Funcion recursiva: decide que hacer con la familia i
    static void backtracking(int i, int puntaje) {
        llamadas++;

        // Caso base: ya se decidio para todas las familias
        if (i == familias.size()) {
            if (puntaje > mejorPuntaje) {
                mejorPuntaje = puntaje;
                for (int k = 0; k < actual.length; k++) {
                    mejor[k] = actual[k];
                }
            }
            return;
        }

        Familia f = familias.get(i);
        int kits = kitsNecesarios(f);

        // Opcion 1: probar la familia en cada albergue con cupo
        for (int j = 0; j < albergues.length; j++) {
            if (ocupados[j] + f.integrantes <= capacidad[j] && kits <= stock) {
                ocupados[j] += f.integrantes;     // probar
                stock -= kits;
                actual[i] = j;

                backtracking(i + 1, puntaje + puntos(f));

                ocupados[j] -= f.integrantes;     // deshacer (retroceder)
                stock += kits;
            }
        }

        // Opcion 2: no asignar a esta familia
        actual[i] = -1;
        backtracking(i + 1, puntaje);
    }

    // ===================== REPORTE =====================
    static void reporte() {
        listarFamilias();
        if (familias.isEmpty()) {
            return;
        }

        int atendidas = 0;
        int prioritarias = 0;
        int altaTotal = 0;
        int altaAtendidas = 0;
        for (int i = 0; i < familias.size(); i++) {
            Familia f = familias.get(i);
            if (f.prioridad == 3) {
                altaTotal++;
            }
            if (f.albergue != -1) {
                atendidas++;
                if (f.prioridad >= 2) {
                    prioritarias++;
                }
                if (f.prioridad == 3) {
                    altaAtendidas++;
                }
            }
        }

        System.out.println("\nFamilias atendidas: " + atendidas + " de " + familias.size());
        System.out.println("Familias prioritarias (alta/media) atendidas: " + prioritarias);
        System.out.println("Familias de prioridad ALTA atendidas: " + altaAtendidas + " de " + altaTotal);
        System.out.println("Dias de ayuda: " + diasAyuda + " (1 kit = " + PERSONAS_POR_KIT
                + " personas x " + DIAS_POR_KIT + " dias)");
        System.out.println("Kits entregados (suma recursiva): " + sumarKits(0));
        System.out.println("Stock restante: " + stock + " de " + STOCK_INICIAL + " kits");

        System.out.println("Ocupacion de albergues:");
        for (int j = 0; j < albergues.length; j++) {
            System.out.println("  " + albergues[j] + ": " + ocupados[j] + "/" + capacidad[j]);
        }
    }

    // Recursividad: suma los kits entregados desde la familia i hasta el final
    static int sumarKits(int i) {
        if (i == familias.size()) {
            return 0;                                   // caso base
        }
        return familias.get(i).kits + sumarKits(i + 1); // caso recursivo
    }

    // ===================== METODOS DE APOYO =====================
    // Kits = (grupos de 5 personas) x (periodos de 10 dias), redondeando hacia arriba
    // Ejemplo con 15 dias: familia de 7 -> 2 grupos x 2 periodos = 4 kits
    static int kitsNecesarios(Familia f) {
        int grupos = (f.integrantes + PERSONAS_POR_KIT - 1) / PERSONAS_POR_KIT;
        int periodos = (diasAyuda + DIAS_POR_KIT - 1) / DIAS_POR_KIT;
        return grupos * periodos;
    }

    static void cambiarDiasAyuda() {
        System.out.println("1) 15 dias (atencion inicial)  2) 30 dias (atencion ampliada)");
        int op = leerEntero("Elija: ");
        while (op != 1 && op != 2) {
            op = leerEntero("Elija 1 o 2: ");
        }
        if (op == 1) {
            diasAyuda = 15;
        } else {
            diasAyuda = 30;
        }
        limpiarAsignaciones();
        System.out.println("Dias de ayuda: " + diasAyuda + ". Vuelva a hacer la asignacion.");
    }

    static void limpiarAsignaciones() {
        for (int j = 0; j < ocupados.length; j++) {
            ocupados[j] = 0;
        }
        stock = STOCK_INICIAL;
        for (int i = 0; i < familias.size(); i++) {
            familias.get(i).albergue = -1;
            familias.get(i).kits = 0;
        }
    }

    static String textoPrioridad(int p) {
        switch (p) {
            case 3: return "ALTA";
            case 2: return "MEDIA";
            default: return "BAJA";
        }
    }

    static int leerEntero(String mensaje) {
        while (true) {
            System.out.print(mensaje);
            try {
                return Integer.parseInt(sc.nextLine().trim());
            } catch (NumberFormatException e) {
                System.out.println("Ingrese un numero valido.");
            }
        }
    }

    // Familias de prueba (en orden de llegada)
    static void cargarDatosPrueba() {
        familias.add(new Familia("Quispe", 7, "Huaico", 1));
        familias.add(new Familia("Mamani", 5, "Lluvia intensa", 3));
        familias.add(new Familia("Condori", 4, "Helada", 2));
        familias.add(new Familia("Flores", 6, "Huaico", 3));
        familias.add(new Familia("Torres", 3, "Sismo", 1));
        familias.add(new Familia("Ramos", 4, "Lluvia intensa", 3));
    }
}
