# problema2
Problema 2: Un restaurante gestiona su menú mediante una matriz
# 1. Matriz del menú: [Nombre del producto, Categoría, Precio base]
menu = [
    ["Hamburguesa Clasica", "Platos Fuertes", 22000],
    ["Pizza Margarita", "Platos Fuertes", 28000],
    ["Ensalada de Aguacate", "Entradas", 16000],
    ["Empanadas x4", "Entradas", 12000],
    ["Jugo Natural", "Bebidas", 8000],
    ["Limonada de Coco", "Bebidas", 11000],
    ["Arroz con leche", "Postres", 12000],
]

# 2. Módulo para calcular el precio final de productos del restaurante
def calcular_precio_final(
    precio_base: float,
    categoria: str,
    categoria_objetivo: str,
    precio_umbral: float,
    descuento: float = 0.15,
) :
    """Aplicamos el descuento si coincide la categoría y el precio es mayor que el umbral."""
    if categoria == categoria_objetivo and precio_base > precio_umbral:
        return round(precio_base * (1 - descuento), 2)
    return precio_base


# 3. Función para mostrar los resultados del menú
def mostrar_promocion_menu(
    matriz_menu, categoria_objetivo, precio_umbral
):
    print(
        f"Promoción activa: 15% de descuento en '{categoria_objetivo}' "
        f"con precio base mayor a ${precio_umbral:,.0f}\n"
    )
    print(f"{'Producto':<22} | {'Precio Base':>12} | {'Precio Final':>12}")
    print("-" * 52)

    for nombre, categoria, precio_base in matriz_menu:
        precio_final = calcular_precio_final(
            precio_base,
            categoria,
            categoria_objetivo,
            precio_umbral,
        )
        print(f"{nombre:<22} | ${precio_base:>11,.0f} | ${precio_final:>11,.0f}")

if __name__ == "__main__":
    CATEGORIA_OBJETIVO = "Platos Fuertes"
    PRECIO_UMBRAL = 20000

    mostrar_promocion_menu(menu, CATEGORIA_OBJETIVO, PRECIO_UMBRAL)
