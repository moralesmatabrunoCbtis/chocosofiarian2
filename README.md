import tkinter as tk
from tkinter import messagebox, scrolledtext
import os
import json
import random
import datetime

# --------------------------
# Archivos persistentes
# --------------------------
productos_file = "productos.json"
inventario_file = "inventario.json"
supervision_file = "supervision.json"
perfil_file = "perfil.txt"

# ==========================
#   CARGA / GUARDADO DE PRODUCTOS
# ==========================
def cargar_productos():
    if os.path.exists(productos_file):
        try:
            with open(productos_file, "r") as f:
                data = json.load(f)
                if isinstance(data, list):
                    return data
        except:
            pass
    # lista por defecto si no existe o falla
    return [
        "Caramelos",
        "Gomitas",
        "Bombones",
        "Paletas",
        "Chocolate artesanal"
    ]

def guardar_productos():
    try:
        with open(productos_file, "w") as f:
            json.dump(productos_proveedor, f, indent=4)
    except Exception as e:
        messagebox.showerror("Error", f"No se pudo guardar productos: {e}")

# ==========================
#   PRODUCTOS DEL PROVEEDOR (ÚNICA LISTA BASE)
#   (Se carga/persiste desde productos.json)
# ==========================
productos_proveedor = cargar_productos()

# ==========================
#   SISTEMA DE INVENTARIO
# ==========================
def cargar_inventario():
    # Si existe, la cargamos y añadimos productos faltantes con 0
    if os.path.exists(inventario_file):
        try:
            with open(inventario_file, "r") as f:
                data = json.load(f)
        except:
            data = {}
        changed = False
        # Asegurar que todos los productos_proveedor estén en inventario
        for prod in productos_proveedor:
            if prod not in data:
                data[prod] = 0  # nuevos productos aparecen con 0 según lo pedido
                changed = True
        # Quitar del inventario productos que ya no estén en el catálogo
        removed = False
        for k in list(data.keys()):
            if k not in productos_proveedor:
                del data[k]
                removed = True
        if changed or removed:
            try:
                with open(inventario_file, "w") as wf:
                    json.dump(data, wf, indent=4)
            except:
                pass
        return data
    # Si no existe, generar con cantidades aleatorias (1-30)
    return {producto: random.randint(1, 30) for producto in productos_proveedor}

def guardar_inventario():
    try:
        with open(inventario_file, "w") as f:
            json.dump(inventario, f, indent=4)
    except Exception as e:
        messagebox.showerror("Error", f"No se pudo guardar inventario: {e}")

inventario = cargar_inventario()

# ==========================
#   SISTEMA DE SUPERVISIÓN (historial de comentarios)
# ==========================
def cargar_supervision():
    if os.path.exists(supervision_file):
        try:
            with open(supervision_file, "r") as f:
                return json.load(f)
        except:
            return []
    return []

def guardar_supervision():
    try:
        with open(supervision_file, "w") as f:
            json.dump(supervision_data, f, indent=4)
    except Exception as e:
        messagebox.showerror("Error", f"No se pudo guardar supervisión: {e}")

supervision_data = cargar_supervision()

# ==========================
#   SISTEMA DE PERFIL
# ==========================
def cargar_perfil():
    if os.path.exists(perfil_file):
        try:
            with open(perfil_file, "r") as f:
                datos = f.read().splitlines()
                if len(datos) == 2:
                    return {"usuario": datos[0], "contraseña": datos[1]}
        except:
            pass
    return {"usuario": "AriProveedor", "contraseña": "123"}

def guardar_perfil(usuario, contraseña):
    try:
        with open(perfil_file, "w") as f:
            f.write(f"{usuario}\n{contraseña}")
    except:
        pass

perfil_usuario = cargar_perfil()
usuario_autenticado = False
en_panel_proveedor = False
en_panel_monitoreo = False  # control para Panel de Monitoreo

# ==========================
#   ELEMENTOS BASE
# ==========================
def limpiar_ventana():
    for widget in root.winfo_children():
        widget.destroy()

def encabezado():
    global menu_btn
    header = tk.Frame(root, bg="#d2b48c", height=80)
    header.pack(fill="x")
    menu_btn = tk.Button(header, text="☰", font=("Helvetica", 20), bg="#d2b48c", bd=0, command=toggle_menu)
    menu_btn.pack(side="left", padx=10)
    tk.Label(header, text="CHOCO CHOFI", font=("Helvetica", 24, "bold"), bg="#d2b48c", fg="#4b2e2e").pack(side="left", padx=10)
    tk.Label(header, text="[LOGO]", font=("Helvetica", 12), bg="#d2b48c").pack(side="right", padx=20)
    tk.Label(root, text="Más que dulces, momentos mágicos", font=("Helvetica", 14), bg="#f5f5dc").pack(pady=10)

def crear_menu():
    global menu_frame
    menu_frame = tk.Frame(root, bg="#f5f5dc", bd=1, relief="solid")

    global en_panel_proveedor, en_panel_monitoreo, usuario_autenticado

    botones = []

    # Prioriza mostrar el menú del panel de monitoreo si está activo
    if en_panel_monitoreo:
        botones = [
            ("PANEL DE MONITOREO", mostrar_panel_monitoreo),
            ("ENTREGA PUNTUAL", mostrar_entrega_puntual),
            ("SUPERVISIÓN DE CALIDAD", mostrar_supervision_calidad),
            ("ACTUALIZACIÓN DE CATÁLOGO", mostrar_actualizar_catalogo),
            ("REGRESAR AL MENÚ", salir_panel_monitoreo)
        ]
    elif en_panel_proveedor:
        botones = [
            ("PANEL DEL PROVEEDOR", mostrar_panel_proveedor),
            ("INVENTARIO", mostrar_inventario),
            ("REABASTECER", mostrar_reabastecimiento),
            ("DISTRIBUIDORES", mostrar_distribuidores),
            ("PRODUCTOS", mostrar_productos_proveedor),
            ("REGRESAR AL MENÚ", salir_panel_proveedor)
        ]
    else:
        botones = [
            ("INICIO", mostrar_inicio),
            ("FORMULARIO DE CONTACTO", mostrar_contacto)
        ]

        if usuario_autenticado:
            botones += [
                ("GESTIÓN DE PERFIL", mostrar_gestion_perfil),
                ("PANEL DEL PROVEEDOR", mostrar_panel_proveedor),
                ("PANEL DE MONITOREO", mostrar_panel_monitoreo)  # opción visible solo al iniciar sesión
            ]
        else:
            botones += [("LOGIN", mostrar_login)]

    for texto, comando in botones:
        btn = tk.Button(menu_frame, text=texto,
                        command=lambda c=comando: [menu_frame.place_forget(), c()],
                        bg="#8b5a2b", fg="white", width=25, anchor="w")
        btn.pack(fill="x")

def toggle_menu():
    if menu_frame.winfo_ismapped():
        menu_frame.place_forget()
    else:
        x = menu_btn.winfo_rootx() - root.winfo_rootx()
        y = menu_btn.winfo_rooty() - root.winfo_rooty() + menu_btn.winfo_height()
        menu_frame.place(x=x, y=y)

# ==========================
#   RETORNAR DESDE PANELES
# ==========================
def salir_panel_proveedor():
    global en_panel_proveedor
    en_panel_proveedor = False
    mostrar_inicio()

def salir_panel_monitoreo():
    global en_panel_monitoreo
    en_panel_monitoreo = False
    mostrar_inicio()

# ==========================
#   PANTALLAS PRINCIPALES
# ==========================
def mostrar_bienvenida():
    limpiar_ventana()
    encabezado()
    bienvenida = tk.Frame(root, bg="#f5f5dc")
    bienvenida.pack(pady=100)
    tk.Label(bienvenida, text="¡Bienvenido a ChocoChofi!", font=("Helvetica", 20, "bold"),
             bg="#f5f5dc", fg="#4b2e2e").pack(pady=20)
    tk.Label(bienvenida, text="Haz clic para comenzar", font=("Helvetica", 14), bg="#f5f5dc").pack(pady=10)
    tk.Button(bienvenida, text="Iniciar", command=mostrar_login, bg="#8b5a2b", fg="white", font=("Helvetica", 12)).pack(pady=10)

def mostrar_inicio():
    global en_panel_proveedor, en_panel_monitoreo
    en_panel_proveedor = False
    en_panel_monitoreo = False

    limpiar_ventana()
    encabezado()
    crear_menu()
    contenido = tk.Frame(root, bg="#f5f5dc")
    contenido.pack(pady=10)
    tk.Label(contenido, text="MISIÓN", font=("Helvetica", 14, "bold"), bg="#f5f5dc").pack()
    tk.Label(contenido, text="Ofrecer dulces que generen momentos mágicos y memorables.", bg="#f5f5dc").pack()
    tk.Label(contenido, text="VISIÓN", font=("Helvetica", 14, "bold"), bg="#f5f5dc").pack(pady=5)
    tk.Label(contenido, text="Ser la marca líder en dulces artesanales en Latinoamérica.", bg="#f5f5dc").pack()
    tk.Label(contenido, text="Datos de la empresa: León, Guanajuato, México. Fundada en 2020.", bg="#f5f5dc").pack(pady=10)

def mostrar_login():
    limpiar_ventana()
    encabezado()
    crear_menu()
    tk.Label(root, text="Inicio de Sesión", font=("Helvetica", 16), bg="#f5f5dc").pack(pady=10)
    tk.Label(root, text="Usuario:", bg="#f5f5dc").pack()
    usuario_entry = tk.Entry(root)
    usuario_entry.pack()
    tk.Label(root, text="Contraseña:", bg="#f5f5dc").pack()
    pass_entry = tk.Entry(root, show="*")
    pass_entry.pack()

    def login():
        global usuario_autenticado
        if usuario_entry.get() == perfil_usuario["usuario"] and pass_entry.get() == perfil_usuario["contraseña"]:
            usuario_autenticado = True
            messagebox.showinfo("Acceso", "Inicio de sesión exitoso")
            mostrar_inicio()
        else:
            messagebox.showerror("Error", "Credenciales incorrectas")

    tk.Button(root, text="Iniciar Sesión", command=login, bg="#8b5a2b", fg="white").pack(pady=10)

# ==========================
#   PANTALLAS CONTACTO
# ==========================
def mostrar_contacto():
    limpiar_ventana()
    encabezado()
    crear_menu()

    tk.Label(root, text="Formulario de Contacto", font=("Helvetica", 16), bg="#f5f5dc").pack(pady=10)

    campos = {}
    for campo in ["Nombre", "Teléfono", "Email", "Mensaje"]:
        tk.Label(root, text=f"{campo}:", bg="#f5f5dc").pack()
        entrada = tk.Entry(root, width=50)
        entrada.pack(pady=2)
        campos[campo] = entrada

    def enviar():
        if all(c.get().strip() for c in campos.values()):
            messagebox.showinfo("Enviado", "Formulario registrado correctamente")
            for c in campos.values():
                c.delete(0, tk.END)
        else:
            messagebox.showwarning("Campos vacíos", "Por favor completa todos los campos")

    tk.Button(root, text="Enviar", command=enviar, bg="#8b5a2b", fg="white").pack(pady=10)

# ==========================
#   GESTIÓN DE PERFIL
# ==========================
def mostrar_gestion_perfil():
    limpiar_ventana()
    encabezado()
    crear_menu()

    tk.Label(root, text="Gestión de Perfil del Usuario", font=("Helvetica", 16), bg="#f5f5dc").pack(pady=10)

    tk.Label(root, text="Nuevo Usuario:", bg="#f5f5dc").pack()
    nuevo_usuario = tk.Entry(root)
    nuevo_usuario.insert(0, perfil_usuario["usuario"])
    nuevo_usuario.pack()

    tk.Label(root, text="Nueva Contraseña:", bg="#f5f5dc").pack()
    nueva_contra = tk.Entry(root, show="*")
    nueva_contra.insert(0, perfil_usuario["contraseña"])
    nueva_contra.pack()

    def guardar():
        perfil_usuario["usuario"] = nuevo_usuario.get()
        perfil_usuario["contraseña"] = nueva_contra.get()
        guardar_perfil(perfil_usuario["usuario"], perfil_usuario["contraseña"])
        messagebox.showinfo("Guardado", "Perfil actualizado correctamente")

    tk.Button(root, text="Guardar Cambios", command=guardar, bg="#8b5a2b", fg="white").pack(pady=10)

# ================================
#   PANTALLAS DEL PROVEEDOR
# ================================
def mostrar_panel_proveedor():
    global en_panel_proveedor, en_panel_monitoreo
    en_panel_proveedor = True
    en_panel_monitoreo = False

    limpiar_ventana()
    encabezado()
    crear_menu()

    tk.Label(root, text="Panel del Proveedor", font=("Helvetica", 18, "bold"), bg="#f5f5dc").pack(pady=20)
    tk.Label(root, text="Selecciona una función del proveedor en el menú.",
             bg="#f5f5dc", font=("Helvetica", 12)).pack(pady=10)

def mostrar_inventario():
    limpiar_ventana()
    encabezado()
    crear_menu()

    tk.Label(root, text="Inventario Actual", font=("Helvetica", 18, "bold"), bg="#f5f5dc").pack(pady=20)

    for producto, cantidad in inventario.items():
        tk.Label(root, text=f"{producto}: {cantidad} unidades", font=("Helvetica", 12), bg="#f5f5dc").pack()

def mostrar_reabastecimiento():
    limpiar_ventana()
    encabezado()
    crear_menu()

    tk.Label(root, text="Reabastecer Inventario", font=("Helvetica", 18, "bold"), bg="#f5f5dc").pack(pady=20)
    tk.Label(root, text="Selecciona un producto:", bg="#f5f5dc").pack()

    seleccion = tk.StringVar(root)
    seleccion.set(productos_proveedor[0] if productos_proveedor else "")
    tk.OptionMenu(root, seleccion, *productos_proveedor).pack()

    tk.Label(root, text="Cantidad a añadir:", bg="#f5f5dc").pack(pady=5)
    cantidad_entry = tk.Entry(root)
    cantidad_entry.pack()

    def reabastecer():
        try:
            cantidad = int(cantidad_entry.get())
            producto = seleccion.get()
            if producto == "":
                messagebox.showwarning("Producto", "No hay productos disponibles para reabastecer.")
                return
            # si el producto no existe en inventario (por seguridad) lo agregamos con 0 antes
            if producto not in inventario:
                inventario[producto] = 0
            inventario[producto] += cantidad
            guardar_inventario()
            messagebox.showinfo("Éxito", f"{producto} reabastecido correctamente")
        except ValueError:
            messagebox.showerror("Error", "Ingresa una cantidad válida")

    tk.Button(root, text="Reabastecer", command=reabastecer, bg="#8b5a2b", fg="white").pack(pady=10)

def mostrar_distribuidores():
    limpiar_ventana()
    encabezado()
    crear_menu()

    tk.Label(root, text="Distribuidores y Fabricantes", font=("Helvetica", 18, "bold"), bg="#f5f5dc").pack(pady=20)

    contactos = {
        "DulceMax S.A.": "dulcemax@proveedor.com",
        "La Casa del Caramelo": "contacto@caramelos.mx",
        "MegaSweet International": "ventas@megasweet.com"
    }

    for nombre, correo in contactos.items():
        tk.Label(root, text=f"{nombre} - {correo}", bg="#f5f5dc", font=("Helvetica", 12)).pack(pady=3)

def mostrar_productos_proveedor():
    limpiar_ventana()
    encabezado()
    crear_menu()

    tk.Label(root, text="Productos del Proveedor", font=("Helvetica", 18, "bold"), bg="#f5f5dc").pack(pady=20)
    tk.Label(root, text="Lista de productos manejados:", bg="#f5f5dc").pack()

    for prod in productos_proveedor:
        tk.Label(root, text=f"- {prod}", bg="#f5f5dc").pack()

# ==========================
#   PANEL DE MONITOREO (NUEVO)
# ==========================
def mostrar_panel_monitoreo():
    global en_panel_monitoreo, en_panel_proveedor
    en_panel_monitoreo = True
    en_panel_proveedor = False

    limpiar_ventana()
    encabezado()
    crear_menu()

    tk.Label(root, text="Panel de Monitoreo del Proveedor", font=("Helvetica", 18, "bold"), bg="#f5f5dc").pack(pady=20)
    tk.Label(root, text="Selecciona una función de monitoreo en el menú.",
             bg="#f5f5dc", font=("Helvetica", 12)).pack(pady=10)

# ---------- Entrega Puntual ----------
def mostrar_entrega_puntual():
    limpiar_ventana()
    encabezado()
    crear_menu()

    tk.Label(root, text="Monitoreo: Entrega Puntual", font=("Helvetica", 18, "bold"), bg="#f5f5dc").pack(pady=20)

    # Horarios ficticios Lunes a Viernes
    horarios = {
        "Lunes": ["08:00 - 10:00", "11:00 - 13:00", "15:00 - 17:00"],
        "Martes": ["08:00 - 10:00", "11:00 - 13:00", "15:00 - 17:00"],
        "Miércoles": ["08:00 - 10:00", "11:00 - 13:00", "15:00 - 17:00"],
        "Jueves": ["08:00 - 10:00", "11:00 - 13:00", "15:00 - 17:00"],
        "Viernes": ["08:00 - 10:00", "11:00 - 13:00", "15:00 - 17:00"]
    }

    for dia, slots in horarios.items():
        frame = tk.Frame(root, bg="#f5f5dc")
        frame.pack(pady=3)
        tk.Label(frame, text=f"{dia}:", font=("Helvetica", 12, "bold"), bg="#f5f5dc").pack(side="left")
        tk.Label(frame, text="  ".join(slots), bg="#f5f5dc").pack(side="left")

# ---------- Supervisión de Calidad ----------
def mostrar_supervision_calidad():
    limpiar_ventana()
    encabezado()
    crear_menu()

    tk.Label(root, text="Monitoreo: Supervisión de Calidad", font=("Helvetica", 18, "bold"), bg="#f5f5dc").pack(pady=10)

    # Formulario: Fecha, Productos (multi select), Comentario (orden: fecha, productos, comentario)
    frm = tk.Frame(root, bg="#f5f5dc")
    frm.pack(pady=5)

    # Fecha
    tk.Label(frm, text="Fecha (YYYY-MM-DD):", bg="#f5f5dc").grid(row=0, column=0, sticky="w", padx=5, pady=2)
    fecha_entry = tk.Entry(frm)
    fecha_entry.grid(row=0, column=1, padx=5, pady=2)
    fecha_entry.insert(0, datetime.date.today().isoformat())

    # Productos - Listbox multi-select
    tk.Label(frm, text="Productos reabastecidos (selecciona uno o varios):", bg="#f5f5dc").grid(row=1, column=0, sticky="nw", padx=5, pady=2)
    productos_listbox = tk.Listbox(frm, selectmode=tk.MULTIPLE, height=6, exportselection=False)
    productos_listbox.grid(row=1, column=1, padx=5, pady=2)
    # rellenar la listbox con productos_proveedor dinámicamente
    def rellenar_productos_listbox():
        productos_listbox.delete(0, tk.END)
        for p in productos_proveedor:
            productos_listbox.insert(tk.END, p)
    rellenar_productos_listbox()

    # Comentario
    tk.Label(frm, text="Comentario:", bg="#f5f5dc").grid(row=2, column=0, sticky="nw", padx=5, pady=2)
    comentario_txt = scrolledtext.ScrolledText(frm, width=40, height=6)
    comentario_txt.grid(row=2, column=1, padx=5, pady=2)

    # Historial (mostrar entradas guardadas)
    tk.Label(root, text="Historial de Supervisión", font=("Helvetica", 14, "bold"), bg="#f5f5dc").pack(pady=8)
    historial_box = scrolledtext.ScrolledText(root, width=70, height=8)
    historial_box.pack(pady=5)

    def refrescar_historial():
        historial_box.config(state="normal")
        historial_box.delete(1.0, tk.END)
        if not supervision_data:
            historial_box.insert(tk.END, "Sin registros aún.\n")
        else:
            for rec in supervision_data:
                fecha = rec.get("fecha", "")
                prods = rec.get("productos", [])
                comentario = rec.get("comentario", "")
                historial_box.insert(tk.END, f"Fecha: {fecha}\nProductos: {', '.join(prods)}\nComentario: {comentario}\n---\n")
        historial_box.config(state="disabled")

    refrescar_historial()

    # Botón guardar
    def guardar_supervision_entry():
        fecha = fecha_entry.get().strip()
        # validar fecha básica YYYY-MM-DD
        try:
            datetime.datetime.strptime(fecha, "%Y-%m-%d")
        except:
            messagebox.showerror("Fecha", "Ingresa una fecha válida en formato YYYY-MM-DD")
            return
        seleccion_indices = productos_listbox.curselection()
        productos_seleccionados = [productos_listbox.get(i) for i in seleccion_indices]
        comentario = comentario_txt.get(1.0, tk.END).strip()

        if not fecha or not productos_seleccionados or not comentario:
            messagebox.showwarning("Campos", "Por favor completa Fecha, Productos y Comentario")
            return

        registro = {
            "fecha": fecha,
            "productos": productos_seleccionados,
            "comentario": comentario
        }
        supervision_data.append(registro)
        guardar_supervision()
        messagebox.showinfo("Guardado", "Registro de supervisión guardado correctamente")
        comentario_txt.delete(1.0, tk.END)
        refrescar_historial()

    tk.Button(root, text="Guardar supervisión", command=guardar_supervision_entry
              ).pack(pady=10)


# ==========================
#   ACTUALIZAR CATÁLOGO (Agregar / Eliminar)
# ==========================
def mostrar_actualizar_catalogo():
    limpiar_ventana()
    encabezado()
    crear_menu()

    tk.Label(root, text="Actualización del Catálogo de Productos",
             font=("Helvetica", 18, "bold"), bg="#f5f5dc").pack(pady=15)

    # Mostrar productos actuales
    frame_list = tk.Frame(root, bg="#f5f5dc")
    frame_list.pack(pady=5)

    tk.Label(frame_list, text="Productos actuales:", font=("Helvetica", 12),
             bg="#f5f5dc").pack()

    lista_box = tk.Listbox(frame_list, width=40, height=8)
    lista_box.pack()

    def refrescar_lista():
        lista_box.delete(0, tk.END)
        for p in productos_proveedor:
            lista_box.insert(tk.END, p)

    refrescar_lista()

    # Campo para añadir producto nuevo
    tk.Label(root, text="Agregar nuevo producto:", bg="#f5f5dc").pack(pady=5)
    nuevo_prod_entry = tk.Entry(root, width=40)
    nuevo_prod_entry.pack()

    def agregar_producto():
        nuevo = nuevo_prod_entry.get().strip()
        if not nuevo:
            messagebox.showwarning("Vacío", "Ingresa un nombre de producto")
            return
        if nuevo in productos_proveedor:
            messagebox.showerror("Duplicado", "El producto ya existe")
            return
        productos_proveedor.append(nuevo)

        # Agregarlo al inventario con 0 unidades
        inventario[nuevo] = 0
        guardar_inventario()
        guardar_productos()
        refrescar_lista()
        messagebox.showinfo("Listo", "Producto agregado")
        nuevo_prod_entry.delete(0, tk.END)

    tk.Button(root, text="Agregar", command=agregar_producto,
              bg="#8b5a2b", fg="white").pack(pady=5)

    # Eliminar producto seleccionado
    def eliminar_producto():
        seleccionado = lista_box.curselection()
        if not seleccionado:
            messagebox.showwarning("Selecciona", "Elige un producto para eliminar")
            return
        prod = lista_box.get(seleccionado)

        confirm = messagebox.askyesno("Confirmar",
                    f"¿Eliminar '{prod}' del catálogo?")

        if confirm:
            productos_proveedor.remove(prod)
            if prod in inventario:
                del inventario[prod]
            guardar_inventario()
            guardar_productos()
            refrescar_lista()
            messagebox.showinfo("Eliminado", "Producto eliminado")

    tk.Button(root, text="Eliminar", command=eliminar_producto,
              bg="#8b5a2b", fg="white").pack(pady=5)


# ==========================
#   INICIAR PROGRAMA
# ==========================
root = tk.Tk()
root.title("ChocoChofi - Sistema Integral")
root.geometry("520x780")
root.config(bg="#f5f5dc")

mostrar_bienvenida()

root.mainloop()
# chocosofiarian2
es una pagina para que los provedores de la empresa chocosofi
