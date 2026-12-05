#include <iostream>
using namespace std;

const int max_items = 25;

bool es_kg_o_litro(char u[]) {
    if (u[0] == 'k' && u[1] == 'g' && u[2] == '\0') {
        return true;
    }
    if (u[0] == 'l' && u[1] == 'i' && u[2] == 't' && u[3] == 'r' &&
        u[4] == 'o' && u[5] == 's' && u[6] == '\0') {
        return true;
    }
    return false;
}

void mostrar_carta(int cant_platos, char platos[][35], float precios[]) {
    cout << endl;
    for (int i = 0; i < 46; i++) {
        cout << "=";
    }
    cout << endl;
    cout << "          POLLERIA DON FERNANDO" << endl;
    cout << "          CARTA DE COMBOS Y BEBIDAS" << endl;
    for (int i = 0; i < 46; i++) {
        cout << "=";
    }
    cout << endl;

    for (int i = 0; i < cant_platos; i++) {
        if (i == 0) {
            cout << endl;
            cout << "  [ COMBOS Y ESPECIALIDADES ]" << endl;
            cout << "  ------------------------------------------" << endl;
        } else if (i == 6) {
            cout << endl;
            cout << "  [ ACOMPANAMIENTOS ]" << endl;
            cout << "  ------------------------------------------" << endl;
        } else if (i == 8) {
            cout << endl;
            cout << "  [ BEBIDAS (VASO Y LITRO) ]" << endl;
            cout << "  ------------------------------------------" << endl;
        }

        if (i + 1 < 10) {
            cout << "  0" << (i + 1) << ". " << platos[i] << " ..... s/ " << precios[i] << endl;
        } else {
            cout << "  " << (i + 1) << ". " << platos[i] << " ..... s/ " << precios[i] << endl;
        }
    }

    cout << endl;
    for (int i = 0; i < 46; i++) {
        cout << "=";
    }
    cout << endl;
    cout << endl;
}

void ver_inventario(int cant_ins, char insumos[][30], char unidades[][10], float stock_costo[][2]) {
    cout << endl;
    for (int i = 0; i < 56; i++) {
        cout << "-";
    }
    cout << endl;
    cout << "               INVENTARIO DE INSUMOS" << endl;
    for (int i = 0; i < 56; i++) {
        cout << "-";
    }
    cout << endl;

    for (int i = 0; i < cant_ins; i++) {
        cout << "  " << (i + 1) << ") " << insumos[i]
             << " | stock: " << stock_costo[i][0] << " " << unidades[i]
             << " | costo x " << unidades[i] << ": s/ " << stock_costo[i][1] << endl;
    }

    for (int i = 0; i < 56; i++) {
        cout << "-";
    }
    cout << endl;
}

void alertas_stock(int cant_ins, char insumos[][30], char unidades[][10],
                   float stock_costo[][2], int ult_venta[]) {
    for (int i = 0; i < cant_ins; i++) {
        if (ult_venta[i] == 1 && es_kg_o_litro(unidades[i]) && stock_costo[i][0] < 3) {
            cout << endl;
            cout << "[ALERTA] Queda poco stock de " << insumos[i]
                 << " (" << stock_costo[i][0] << " " << unidades[i] << ")" << endl;
        }
    }
}

void agregar_plato(int &cant_platos, int &cant_ins, char platos[][35], float precios[],
                   int vendidos[], char insumos[][30], char unidades[][10],
                   float stock_costo[][2], float receta[][max_items]) {
    if (cant_platos >= max_items) {
        cout << "no se pueden agregar mas platos (limite alcanzado)." << endl;
        return;
    }

    float precio_nuevo;
    int num_ins_receta;
    char resp_ins;

    cout << endl;
    cout << "--- agregar combo o bebida a la carta ---" << endl;
    cout << "nombre (sin espacios): ";
    cin >> platos[cant_platos];

    cout << "precio de venta (s/): ";
    cin >> precio_nuevo;

    if (precio_nuevo <= 0) {
        cout << "precio no valido." << endl;
        return;
    }

    precios[cant_platos] = precio_nuevo;
    vendidos[cant_platos] = 0;

    for (int j = 0; j < max_items; j++) {
        receta[cant_platos][j] = 0;
    }

    if (cant_ins < max_items) {
        cout << "desea agregar un insumo nuevo antes de armar la receta? (s/n): ";
        cin >> resp_ins;
        while ((resp_ins == 's' || resp_ins == 'S') && cant_ins < max_items) {
            float stock_ini, costo_ini;
            cout << "nombre del insumo nuevo (sin espacios): ";
            cin >> insumos[cant_ins];
            cout << "unidad (ej. kg, unid, litros): ";
            cin >> unidades[cant_ins];
            cout << "stock inicial: ";
            cin >> stock_ini;
            cout << "costo por " << unidades[cant_ins] << " (s/): ";
            cin >> costo_ini;

            if (stock_ini >= 0 && costo_ini > 0) {
                stock_costo[cant_ins][0] = stock_ini;
                stock_costo[cant_ins][1] = costo_ini;
                for (int p = 0; p < max_items; p++) {
                    receta[p][cant_ins] = 0;
                }
                cant_ins++;
                cout << "insumo nuevo registrado." << endl;
            } else {
                cout << "datos del insumo no validos." << endl;
            }

            if (cant_ins < max_items) {
                cout << "desea agregar otro insumo nuevo? (s/n): ";
                cin >> resp_ins;
            } else {
                resp_ins = 'n';
            }
        }
    }

    ver_inventario(cant_ins, insumos, unidades, stock_costo);
    cout << "cuantos insumos distintos usa? (1-" << cant_ins << "): ";
    cin >> num_ins_receta;

    if (num_ins_receta <= 0 || num_ins_receta > cant_ins) {
        cout << "cantidad de insumos no valida." << endl;
        return;
    }

    for (int k = 0; k < num_ins_receta; k++) {
        int num_ing, pos_ing;
        float cant_usa;

        cout << "ingrese numero de insumo #" << (k + 1) << ": ";
        cin >> num_ing;
        pos_ing = num_ing - 1;

        if (pos_ing < 0 || pos_ing >= cant_ins) {
            cout << "escribe un numero de insumo valido" << endl;
            k--;
        } else {
            cout << "cuanto de " << insumos[pos_ing]
                 << " (" << unidades[pos_ing] << ") usa por unidad?: ";
            cin >> cant_usa;

            if (cant_usa > 0) {
                receta[cant_platos][pos_ing] = cant_usa;
            } else {
                cout << "cantidad debe ser mayor a 0, intente de nuevo." << endl;
                k--;
            }
        }
    }

    cant_platos++;
    cout << "agregado correctamente a la carta." << endl;
}

void imprimir_boleta_formato(char dni[], int num_boleta, char det_platos[][35], int det_cant[],
                             float det_precios[], int cant_det) {
    float total_bol = 0;

    cout << endl;
    for (int i = 0; i < 42; i++) {
        cout << "*";
    }
    cout << endl;
    cout << "        POLLERIA DON FERNANDO" << endl;
    cout << "      BOLETA DE VENTA ELECTRONICA" << endl;
    cout << "  Nro: " << num_boleta << "   |   Cliente DNI: " << dni << endl;
    for (int i = 0; i < 42; i++) {
        cout << "-";
    }
    cout << endl;

    for (int i = 0; i < cant_det; i++) {
        float importe = det_precios[i] * det_cant[i];
        total_bol += importe;
        cout << "  " << (i + 1) << ". " << det_platos[i] << endl;
        cout << "     " << det_cant[i] << " x s/ " << det_precios[i] << "  -->  s/ " << importe << endl;
        for (int j = 0; j < 38; j++) {
            cout << ".";
        }
        cout << endl;
    }

    float subtotal = total_bol / 1.18;
    float igv = total_bol - subtotal;

    cout << "  SUBTOTAL : s/ " << subtotal << endl;
    cout << "  IGV (18%): s/ " << igv << endl;
    cout << "  TOTAL    : s/ " << total_bol << endl;
    for (int i = 0; i < 42; i++) {
        cout << "*";
    }
    cout << endl;
    cout << endl;
}

float kg_papa_por_unidad(int cant) {
    if (cant >= 6) {
        return 0.5;
    } else if (cant >= 3) {
        return 0.35;
    } else {
        return 0.25;
    }
}

void vender_producto(int cant_platos, int cant_ins, char platos[][35], float precios[],
                     char insumos[][30], char unidades[][10], float stock_costo[][2],
                     float receta[][max_items], int vendidos[], float &ingresos,
                     float &costos, int ult_venta[],
                     char ped_platos[][max_items][35], int ped_cant[][max_items],
                     float ped_precios[][max_items], int ped_n_items[],
                     float ped_totales[], int ped_emitida[], int &cant_pedidos) {
    if (cant_pedidos >= max_items) {
        cout << "no se pueden registrar mas pedidos (limite alcanzado)." << endl;
        return;
    }

    char det_platos[max_items][35];
    int det_cant[max_items];
    float det_precios[max_items];
    float descontado[max_items] = {0};
    int cant_det = 0;
    char otro = 's';

    mostrar_carta(cant_platos, platos, precios);

    while ((otro == 's' || otro == 'S') && cant_det < max_items) {
        int sel_plato, cant;
        cout << "elija opcion (1-" << cant_platos << "): ";
        cin >> sel_plato;
        cout << "cantidad: ";
        cin >> cant;

        int pos = sel_plato - 1;
        if (pos < 0 || pos >= cant_platos || cant <= 0) {
            cout << "opcion o cantidad invalida." << endl;
        } else {
            float factor_papa = kg_papa_por_unidad(cant);
            int hay_stock = 1;

            for (int j = 0; j < cant_ins; j++) {
                float gasto = receta[pos][j] * cant;
                if (j == 1 && receta[pos][j] > 0) {
                    gasto = factor_papa * cant;
                }
                if (gasto > 0 && stock_costo[j][0] < gasto) {
                    cout << "falta stock de " << insumos[j]
                         << " (necesita " << gasto << " " << unidades[j]
                         << ", hay " << stock_costo[j][0] << " " << unidades[j] << ")" << endl;
                    hay_stock = 0;
                }
            }

            if (hay_stock == 1) {
                float costo_item = 0;
                for (int j = 0; j < cant_ins; j++) {
                    float gasto = receta[pos][j] * cant;
                    if (j == 1 && receta[pos][j] > 0) {
                        gasto = factor_papa * cant;
                    }
                    if (gasto > 0) {
                        stock_costo[j][0] -= gasto;
                        descontado[j] += gasto;
                        costo_item += gasto * stock_costo[j][1];
                    }
                }

                vendidos[pos] += cant;
                ingresos += precios[pos] * cant;
                costos += costo_item;

                for (int c = 0; c < 35; c++) {
                    det_platos[cant_det][c] = platos[pos][c];
                }
                det_cant[cant_det] = cant;
                det_precios[cant_det] = precios[pos];
                cant_det++;

                cout << "producto agregado a la venta." << endl;
            } else {
                cout << "el producto no se pudo agregar por falta de insumos." << endl;
            }
        }

        if (cant_det < max_items) {
            cout << "que otro producto desea? (s/n): ";
            cin >> otro;
        } else {
            otro = 'n';
        }
    }

    if (cant_det > 0) {
        for (int j = 0; j < cant_ins; j++) {
            ult_venta[j] = 0;
        }

        cout << endl;
        cout << "--- insumos descontados en esta venta ---" << endl;
        for (int j = 0; j < cant_ins; j++) {
            if (descontado[j] > 0) {
                ult_venta[j] = 1;
                cout << "  " << insumos[j] << ": se resto "
                     << descontado[j] << " " << unidades[j]
                     << " (queda: " << stock_costo[j][0] << " " << unidades[j] << ")" << endl;
            }
        }

        alertas_stock(cant_ins, insumos, unidades, stock_costo, ult_venta);

        float total_ped = 0;
        for (int i = 0; i < cant_det; i++) {
            for (int c = 0; c < 35; c++) {
                ped_platos[cant_pedidos][i][c] = det_platos[i][c];
            }
            ped_cant[cant_pedidos][i] = det_cant[i];
            ped_precios[cant_pedidos][i] = det_precios[i];
            total_ped += det_precios[i] * det_cant[i];
        }
        ped_n_items[cant_pedidos] = cant_det;
        ped_totales[cant_pedidos] = total_ped;
        ped_emitida[cant_pedidos] = 0;
        cant_pedidos++;

        cout << "venta registrada. pedido #" << cant_pedidos;
    } else {
        cout << "no se registro ningun producto." << endl;
    }
}

void imprimir_boleta(int cant_pedidos, char ped_platos[][max_items][35],
                     int ped_cant[][max_items], float ped_precios[][max_items],
                     int ped_n_items[], float ped_totales[], int ped_emitida[],
                     int &num_boleta, char bol_dni[][20], int bol_num[],
                     float bol_totales[], int &cant_boletas) {
    if (cant_pedidos == 0) {
        cout << endl;
        cout << "no hay pedidos registrados para emitir boleta." << endl;
        return;
    }

    cout << endl;
    cout << "--- PEDIDOS REGISTRADOS ---" << endl;
    for (int i = 0; i < cant_pedidos; i++) {
        cout << "  " << (i + 1) << ") pedido #" << (i + 1)
             << " | total: s/ " << ped_totales[i];
        if (ped_emitida[i] == 1) {
            cout << "  [BOLETA EMITIDA]";
        } else {
            cout << "  [PENDIENTE]";
        }
        cout << endl;
    }

    int sel_ped;
    cout << "elija pedido para emitir boleta (1-" << cant_pedidos << "): ";
    cin >> sel_ped;

    int pos = sel_ped - 1;
    if (pos < 0 || pos >= cant_pedidos) {
        cout << "numero de pedido no valido." << endl;
        return;
    }

    char dni[20];
    cout << "ingrese dni del cliente: ";
    cin >> dni;

    imprimir_boleta_formato(dni, num_boleta, ped_platos[pos], ped_cant[pos],
                            ped_precios[pos], ped_n_items[pos]);

    if (ped_emitida[pos] == 0 && cant_boletas < max_items) {
        for (int c = 0; c < 20; c++) {
            bol_dni[cant_boletas][c] = dni[c];
        }
        bol_num[cant_boletas] = num_boleta;
        bol_totales[cant_boletas] = ped_totales[pos];
        cant_boletas++;
        ped_emitida[pos] = 1;
    }
    num_boleta++;
}

void abastecer_insumo(int cant_ins, char insumos[][30], char unidades[][10], float stock_costo[][2]) {
    int sel_ins;
    float cant_sum;

    ver_inventario(cant_ins, insumos, unidades, stock_costo);
    cout << "elija insumo a abastecer (1-" << cant_ins << "): ";
    cin >> sel_ins;

    int pos = sel_ins - 1;
    if (pos < 0 || pos >= cant_ins) {
        cout << "escribe un numero de insumo valido" << endl;
        return;
    }

    cout << "cantidad a agregar: ";
    cin >> cant_sum;

    if (cant_sum <= 0) {
        cout << "cantidad debe ser mayor a 0." << endl;
    } else {
        stock_costo[pos][0] += cant_sum;
        cout << "abastecido. nuevo stock de " << insumos[pos]
             << ": " << stock_costo[pos][0] << " " << unidades[pos] << endl;
    }
}

void reporte_ventas(int cant_platos, char platos[][35], int vendidos[],
                    int cant_boletas, int bol_num[], char bol_dni[][20], float bol_totales[]) {
    int total_unid = 0;
    for (int i = 0; i < cant_platos; i++) {
        total_unid += vendidos[i];
    }

    cout << endl;
    cout << "--- REPORTE DE VENTAS ---" << endl;
    if (total_unid == 0) {
        cout << "aun no hay ventas registradas." << endl;
    } else {
        int mayor_venta = -1;
        for (int i = 0; i < cant_platos; i++) {
            cout << "  " << platos[i]
                 << " -> vendidos: " << vendidos[i] << endl;
            if (vendidos[i] > mayor_venta) {
                mayor_venta = vendidos[i];
            }
        }

        cout << "  mas vendido (cantidad real " << mayor_venta << "): ";
        for (int i = 0; i < cant_platos; i++) {
            if (vendidos[i] == mayor_venta) {
                cout << platos[i] << " ";
            }
        }
        cout << endl;
    }

    cout << endl;
    cout << "--- boletas emitidas ---" << endl;
    if (cant_boletas == 0) {
        cout << "no hay boletas emitidas." << endl;
    } else {
        for (int i = 0; i < cant_boletas; i++) {
            cout << "  boleta #" << bol_num[i]
                 << " | dni: " << bol_dni[i]
                 << " | total: s/ " << bol_totales[i] << endl;
        }
    }
}

void reporte_financiero(float ingresos, float costos) {
    float base_imp = ingresos / 1.18;
    float igv_total = ingresos - base_imp;
    float resultado = base_imp - costos;

    cout << endl;
    cout << "---- REPORTE FINANCIERO ----" << endl;
    cout << "  ingresos totales (con igv): s/ " << ingresos << endl;
    cout << "  base imponible (sin igv)   : s/ " << base_imp << endl;
    cout << "  igv acumulado (18%)       : s/ " << igv_total << endl;
    cout << "  costo de insumos          : s/ " << costos << endl;
    if (resultado >= 0) {
        cout << "  ganancia neta             : s/ " << resultado << endl;
    } else {
        cout << "  perdida neta              : s/ " << (resultado * -1) << endl;
    }
}

int main() {
    int cant_platos = 10;
    int cant_ins = 7;
    int opcion, num_boleta = 1;
    float ingresos = 0, costos = 0;

    char platos[max_items][35] = {
        "combo familiar",
        "combo pareja",
        "combo personal",
        "combo mostrito",
        "combo chaufero",
        "combo salchipapero",
        "porcion de papas",
        "ensalada clasica",
        "vaso de chicha",
        "litro de chicha"
    };
    float precios[max_items] = {89, 49, 27, 24, 22, 18, 10, 9, 5, 14};
    int vendidos[max_items] = {0};

    char insumos[max_items][30] = {
        "pollo",
        "papas",
        "arroz",
        "lechuga",
        "hotdog",
        "gaseosa",
        "chicha"
    };
    char unidades[max_items][10] = {
        "kg",
        "kg",
        "kg",
        "kg",
        "unid",
        "unid",
        "litros"
    };
    float stock_costo[max_items][2] = {
        {35, 10.5},
        {45, 2.8},
        {30, 4.2},
        {15, 3},
        {40, 1.2},
        {35, 3.2},
        {25, 2}
    };

    int ult_venta[max_items] = {0};

    float receta[max_items][max_items];
    for (int i = 0; i < max_items; i++) {
        for (int j = 0; j < max_items; j++) {
            receta[i][j] = 0;
        }
    }

    receta[0][0] = 1.6;  receta[0][1] = 0.25; receta[0][2] = 0.15; receta[0][3] = 0.08; receta[0][5] = 1;
    receta[1][0] = 0.8;  receta[1][1] = 0.25; receta[1][2] = 0.1;  receta[1][3] = 0.05; receta[1][5] = 1;
    receta[2][0] = 0.4;  receta[2][1] = 0.25; receta[2][2] = 0.05; receta[2][3] = 0.03; receta[2][6] = 0.25;
    receta[3][0] = 0.4;  receta[3][1] = 0.25; receta[3][2] = 0.25; receta[3][3] = 0.03;
    receta[4][0] = 0.2;  receta[4][2] = 0.3;  receta[4][3] = 0.02;
    receta[5][1] = 0.25; receta[5][3] = 0.02; receta[5][4] = 3;
    receta[6][1] = 0.25;
    receta[7][3] = 0.15;
    receta[8][6] = 0.25;
    receta[9][6] = 1;

    char ped_platos[max_items][max_items][35];
    int ped_cant[max_items][max_items];
    float ped_precios[max_items][max_items];
    int ped_n_items[max_items];
    float ped_totales[max_items];
    int ped_emitida[max_items] = {0};
    int cant_pedidos = 0;

    char bol_dni[max_items][20];
    int bol_num[max_items];
    float bol_totales[max_items];
    int cant_boletas = 0;

    do {
        cout << endl;
        cout << "==========================================" << endl;
        cout << "         POLLERIA DON FERNANDO" << endl;
        cout << "==========================================" << endl;
        cout << "  1. ver carta" << endl;
        cout << "  2. vender producto" << endl;
        cout << "  3. ver inventario" << endl;
        cout << "  4. abastecer insumos" << endl;
        cout << "  5. agregar combo o bebida a la carta" << endl;
        cout << "  6. imprimir boleta" << endl;
        cout << "  7. reporte de ventas" << endl;
        cout << "  8. reporte financiero" << endl;
        cout << "  0. salir" << endl;
        cout << "------------------------------------------" << endl;
        cout << "ingrese una opcion: ";
        cin >> opcion;

        switch (opcion) {
            case 1:
                mostrar_carta(cant_platos, platos, precios);
                break;
            case 2:
                vender_producto(cant_platos, cant_ins, platos, precios, insumos, unidades,
                                stock_costo, receta, vendidos, ingresos, costos, ult_venta,
                                ped_platos, ped_cant, ped_precios, ped_n_items,
                                ped_totales, ped_emitida, cant_pedidos);
                break;
            case 3:
                ver_inventario(cant_ins, insumos, unidades, stock_costo);
                break;
            case 4:
                abastecer_insumo(cant_ins, insumos, unidades, stock_costo);
                break;
            case 5:
                agregar_plato(cant_platos, cant_ins, platos, precios, vendidos,
                              insumos, unidades, stock_costo, receta);
                break;
            case 6:
                imprimir_boleta(cant_pedidos, ped_platos, ped_cant, ped_precios,
                                ped_n_items, ped_totales, ped_emitida, num_boleta,
                                bol_dni, bol_num, bol_totales, cant_boletas);
                break;
            case 7:
                reporte_ventas(cant_platos, platos, vendidos, cant_boletas,
                               bol_num, bol_dni, bol_totales);
                break;
            case 8:
                reporte_financiero(ingresos, costos);
                break;
            case 0:
                cout << "cerrando programa..." << endl;
                break;
            default:
                cout << "Escribe una opcion entre 1 y 8" << endl;
                break;
        }
    } while (opcion != 0);

    return 0;
}
