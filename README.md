# Control-de-Asistencia-
# ⏱️ Sistema de Control de Asistencia y Horarios (Rocky Linux / RHEL)

Este es un software profesional de gestión de personal, control de horarios, fichajes y bajas laborales. Está desarrollado en **Python con Flask** y una base de datos ligera **SQLite3**, diseñado para ejecutarse de forma nativa en servidores de nivel empresarial como **Rocky Linux / Red Hat Enterprise Linux (RHEL)**.

La interfaz web es 100% responsiva, lo que permite a los empleados fichar desde el ordenador de la oficina o desde **dispositivos móviles de forma táctil** a través de Google Chrome.

## 🚀 Características del Sistema

*   **Privacidad y Seguridad Blindada (`/`)**: Pantalla limpia de uso diario para empleados. No hay enlaces visibles hacia la administración para evitar sabotajes.
*   **Panel de Control Oculto (`/admin`)**: Ruta exclusiva para el Administrador donde se gestiona la plantilla, se tramitan bajas y se accede al historial.
*   **Ficha de Alta Independiente (`/alta`)**: Formulario para introducir nuevos empleados con campos de texto libre para personalizar los turnos sin restricciones.
*   **Confirmación de Seguridad**: Ventana flotante en JavaScript que solicita confirmación al usuario antes de modificar o insertar datos en el servidor.
*   **Ficha de Modificaciones (`/editar`)**: Permite actualizar el nombre, puesto o turno de cualquier trabajador activo.
*   **Reportes Oficiales en PDF (`/pdf`)**: Motor nativo que genera un expediente formal e imprimible de asistencia utilizando `wkhtmltopdf`.
*   **Optimización Automática de Base de Datos**: Filtro inteligente de autolimpieza que mantiene la tabla de fichajes limitada a los **últimos 25 registros** para asegurar un rendimiento óptimo del servidor.

---

## 📂 Estructura del Proyecto

El software se organiza dentro de la ruta `/root/sistema_horarios/` con la siguiente estructura:

```text
sistema_horarios/
│
├── app.py                  # Motor central del servidor (Python + Flask)
├── base_datos.py           # Script de inicialización de la base de datos
├── horarios.db             # Archivo físico de la base de datos SQLite3
│
└── templates/              # Carpeta de interfaces visuales (HTML/CSS)
    ├── index.html          # Portada de fichaje para empleados
    ├── admin.html          # Panel de control del administrador
    ├── alta.html           # Formulario de alta de trabajadores
    ├── editar.html         # Formulario de modificación de ficha
    └── reporte_pdf.html    # Plantilla limpia de impresión para PDF
```

---

## 💻 Código Fuente del Sistema

### 1. Inicializador de Base de Datos (`base_datos.py`)
```python
import sqlite3

def inicializar_bd():
    conexion = sqlite3.connect('horarios.db')
    cursor = conexion.cursor()

    cursor.execute('''
        CREATE TABLE IF NOT EXISTS empleados (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            nombre TEXT NOT NULL,
            rol TEXT,
            turno TEXT,
            activo INTEGER DEFAULT 1
        )
    ''')

    cursor.execute('''
        CREATE TABLE IF NOT EXISTS fichajes (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            empleado_id INTEGER,
            fecha TEXT,
            entrada TEXT,
            salida TEXT,
            FOREIGN KEY(empleado_id) REFERENCES empleados(id)
        )
    ''')

    conexion.commit()
    conexion.close()
    print("¡Base de datos 'horarios.db' inicializada correctamente!")

if __name__ == '__main__':
    inicializar_bd()
```

### 2. Motor Central del Servidor (`app.py`)
```python
from flask import Flask, render_template, request, redirect, url_for, make_response
import sqlite3
import pdfkit
from datetime import datetime

app = Flask(__name__)

def conectar_bd():
    conexion = sqlite3.connect('horarios.db')
    conexion.row_factory = sqlite3.Row
    return conexion

@app.route('/')
def inicio():
    conexion = conectar_bd()
    cursor = conexion.cursor()
    cursor.execute("SELECT id, nombre, rol, turno FROM empleados WHERE activo = 1")
    empleados = cursor.fetchall()
    conexion.close()
    mensaje = request.args.get('mensaje', None)
    return render_template('index.html', empleados=empleados, mensaje=mensaje)

@app.route('/admin')
def admin():
    conexion = conectar_bd()
    cursor = conexion.cursor()
    cursor.execute("SELECT id, nombre, rol, turno FROM empleados WHERE activo = 1")
    activos = cursor.fetchall()
    cursor.execute("SELECT id, nombre, rol, turno FROM empleados WHERE activo = 0")
    bajas = cursor.fetchall()
    conexion.close()
    mensaje = request.args.get('mensaje', None)
    return render_template('admin.html', activos=activos, bajas=bajas, mensaje=mensaje)

@app.route('/alta')
def alta():
    return render_template('alta.html')

@app.route('/historial')
def historial():
    conexion = conectar_bd()
    cursor = conexion.cursor()
    cursor.execute('''
        SELECT f.fecha, f.entrada, f.salida, e.nombre, e.rol 
        FROM fichajes f 
        JOIN empleados e ON f.empleado_id = e.id 
        ORDER BY f.fecha DESC, f.entrada DESC
    ''')
    registros = cursor.fetchall()
    conexion.close()
    return render_template('historial.html', registros=registros)

@app.route('/editar/<int:id>')
def editar(id):
    conexion = conectar_bd()
    cursor = conexion.cursor()
    cursor.execute("SELECT id, nombre, rol, turno FROM empleados WHERE id = ?", (id,))
    empleado = cursor.fetchone()
    conexion.close()
    return render_template('editar.html', empleado=empleado)

@app.route('/pdf/<int:id>')
def exportar_pdf(id):
    conexion = conectar_bd()
    cursor = conexion.cursor()
    cursor.execute("SELECT id, nombre, rol, turno, activo FROM empleados WHERE id = ?", (id,))
    empleado = cursor.fetchone()
    cursor.execute("SELECT fecha, entrada, salida FROM fichajes WHERE empleado_id = ? ORDER BY fecha DESC", (id,))
    fichajes = cursor.fetchall()
    conexion.close()

    html_renderizado = render_template('reporte_pdf.html', empleado=empleado, fichajes=fichajes)
    configuracion_pdf = pdfkit.configuration(wkhtmltopdf='/usr/local/bin/wkhtmltopdf')
    options = {'enable-local-file-access': None, 'encoding': 'UTF-8'}
    pdf = pdfkit.from_string(html_renderizado, False, options=options, configuration=configuracion_pdf)
    
    response = make_response(pdf)
    response.headers['Content-Type'] = 'application/pdf'
    response.headers['Content-Disposition'] = f'inline; filename=Ficha_{id}.pdf'
    return response

@app.route('/fichar', methods=['POST'])
def fichar():
    empleado_id = request.form.get('empleado_id')
    accion = request.form.get('accion')
    fecha_actual = datetime.now().strftime('%Y-%m-%d')
    hora_actual = datetime.now().strftime('%H:%M:%S')
    
    conexion = conectar_bd()
    cursor = conexion.cursor()
    cursor.execute("SELECT nombre FROM empleados WHERE id = ?", (empleado_id,))
    fila = cursor.fetchone()
    nombre_empleado = fila['nombre'] if fila else "Empleado"

    if accion == 'entrada':
        cursor.execute("INSERT INTO fichajes (empleado_id, fecha, entrada) VALUES (?, ?, ?)", 
                       (empleado_id, fecha_actual, hora_actual))
        msg = f"¡Entrada registrada para {nombre_empleado} a las {hora_actual}!"
    else:
        cursor.execute("SELECT id FROM fichajes WHERE empleado_id = ? AND fecha = ? AND salida IS NULL ORDER BY id DESC LIMIT 1", 
                       (empleado_id, fecha_actual))
        registro = cursor.fetchone()
        if registro:
            cursor.execute("UPDATE fichajes SET salida = ? WHERE id = ?", (hora_actual, registro['id']))
            msg = f"¡Salida registrada para {nombre_empleado} a las {hora_actual}!"
        else:
            cursor.execute("INSERT INTO fichajes (empleado_id, fecha, salida) VALUES (?, ?, ?)", 
                           (empleado_id, fecha_actual, hora_actual))
            msg = f"¡Salida registrada directamente para {nombre_empleado} a las {hora_actual}!"

    # Filtro automático de autolimpieza fijado a 25 registros
    cursor.execute('''
        DELETE FROM fichajes 
        WHERE id NOT IN (
            SELECT id FROM fichajes 
            ORDER BY fecha DESC, entrada DESC, id DESC 
            LIMIT 25
        )
    ''')

    conexion.commit()
    conexion.close()
    return redirect(url_for('inicio', mensaje=msg))

@app.route('/agregar_empleado', methods=['POST'])
def agregar_empleado():
    nombre = request.form.get('nombre')
    rol = request.form.get('rol')
    turno = request.form.get('turno')
    conexion = conectar_bd()
    cursor = conexion.cursor()
    cursor.execute("INSERT INTO empleados (nombre, rol, turno, activo) VALUES (?, ?, ?, 1)", (nombre, rol, turno))
    conexion.commit()
    conexion.close()
    return redirect(url_for('admin', mensaje=f"¡Empleado {nombre} dado de alta con éxito!"))

@app.route('/actualizar_empleado', methods=['POST'])
def actualizar_empleado():
    id_emp = request.form.get('id')
    nombre = request.form.get('nombre')
    rol = request.form.get('rol')
    turno = request.form.get('turno')
    conexion = conectar_bd()
    cursor = conexion.cursor()
    cursor.execute("UPDATE empleados SET nombre = ?, rol = ?, turno = ? WHERE id = ?", (nombre, rol, turno, id_emp))
    conexion.commit()
    conexion.close()
    return redirect(url_for('admin', mensaje=f"¡Datos de {nombre} actualizados con éxito!"))

@app.route('/baja_empleado/<int:id>')
def baja_empleado(id):
    conexion = conectar_bd()
    cursor = conexion.cursor()
    cursor.execute("UPDATE empleados SET activo = 0 WHERE id = ?", (id,))
    conexion.commit()
    conexion.close()
    return redirect(url_for('admin', mensaje="El empleado ha sido dado de baja en el sistema."))

@app.route('/descargar_backup')
def descargar_backup():
    import os
    from flask import send_file
    ruta_archivo = 'copia_final_horarios.tar.gz'
    if os.path.exists(ruta_archivo):

return send_file(ruta_archivo, as_attachment=True)return "Error: El archivo de copia de seguridad no existe.", 404if name == 'main':app.run(host='0.0.0.0', port=8000, debug=True)```🎨 Diseños de Interfaz (templates/)Portada de Fichaje (index.html)```htmlControl de Horarios - Rocky Linuxbody { font-family: 'Segoe UI', Arial, sans-serif; background-color: #f4f6f9; margin: 0; padding: 20px; display: flex; justify-content: center; align-items: center; min-height: 100vh; }.container { background: white; padding: 30px; border-radius: 12px; box-shadow: 0 4px 15px rgba(0,0,0,0.08); max-width: 500px; width: 100%; text-align: center; }h1 { color: #1e3a8a; margin-bottom: 5px; }p { color: #64748b; margin-bottom: 25px; }select, button { width: 100%; padding: 12px; margin: 10px 0; border-radius: 6px; font-size: 16px; box-sizing: border-box; }select { border: 1px solid #cbd5e1; background: #fff; font-weight: 500; color: #334155; }.btn-in { background-color: #10b981; color: white; border: none; cursor: pointer; font-weight: bold; }.btn-in:hover { background-color: #059669; }.btn-out { background-color: #ef4444; color: white; border: none; cursor: pointer; font-weight: bold; }.btn-out:hover { background-color: #dc2626; }.alert { padding: 12px; border-radius: 6px; margin-bottom: 15px; font-weight: bold; }.success { background-color: #d1fae5; color: #065f46; border: 1px solid #a7f3d0; }⏱️ Control de AsistenciaSoftware de fichaje ejecutado en Red Hat{% if mensaje %}{{ mensaje }}{% endif %}Selecciona tu nombre:{% for emp in empleados %}{{ emp['nombre'] }} — ({{ emp['rol'] }}){% endfor %}🛫 Fichar Entrada🛬 Fichar Salida```Panel de Control del Administrador (admin.html)```htmlPanel de Administraciónbody { font-family: 'Segoe UI', Arial, sans-serif; background-color: #f4f6f9; margin: 0; padding: 20px; display: flex; justify-content: center; }.container { background: white; padding: 30px; border-radius: 12px; box-shadow: 0 4px 15px rgba(0,0,0,0.08); max-width: 900px; width: 100%; }h1 { color: #1e3a8a; margin-top: 0; font-size: 24px; text-align: center; }.header-actions { display: flex; justify-content: space-between; align-items: center; margin-bottom: 20px; }.btn-blue { background-color: #2563eb; color: white; border: none; padding: 10px 18px; border-radius: 6px; font-weight: bold; cursor: pointer; text-decoration: none; font-size: 14px; }.btn-blue:hover { background-color: #1d4ed8; }.btn-green { background-color: #10b981; color: white; border: none; padding: 10px 18px; border-radius: 6px; font-weight: bold; cursor: pointer; text-decoration: none; font-size: 14px; margin-right: 10px; }.btn-green:hover { background-color: #059669; }.btn-action { padding: 5px 10px; border-radius: 4px; cursor: pointer; text-decoration: none; font-size: 12px; font-weight: bold; display: inline-block; margin-right: 4px; }.btn-edit { background-color: #0ea5e9; color: white; }.btn-edit:hover { background-color: #0284c7; }.btn-pdf { background-color: #10b981; color: white; }.btn-pdf:hover { background-color: #059669; }.btn-danger { background-color: #ef4444; color: white; }.btn-danger:hover { background-color: #dc2626; }.alert { padding: 12px; border-radius: 6px; margin-bottom: 15px; font-weight: bold; text-align: center; background-color: #d1fae5; color: #065f46; }.back-link { color: #64748b; text-decoration: none; font-size: 14px; font-weight: 500; }h2 { color: #334155; font-size: 18px; margin-top: 30px; margin-bottom: 10px; padding-bottom: 5px; border-bottom: 2px solid #e2e8f0; }table { width: 100%; border-collapse: collapse; margin-bottom: 20px; font-size: 14px; }th, td { padding: 12px; text-align: left; border-bottom: 1px solid #e2e8f0; }th { background-color: #f8fafc; color: #475569; font-weight: bold; }.text-muted { color: #94a3b8; }⬅️ Ver Pantalla de Fichaje📋 Ver Historial Horarios👤 Registrar Nuevo Trabajador⚙️ Panel de Control del AdministradorGestión exclusiva de altas, bajas, modificaciones y reportes impresos{% if mensaje %}{{ mensaje }}{% endif %}👥 Plantilla Activa📉 Historial de Personal de Baja```Ficha de Alta (alta.html)```htmlFicha de Alta - Nuevo Trabajadorbody { font-family: 'Segoe UI', Arial, sans-serif; background-color: #f4f6f9; margin: 0; padding: 20px; display: flex; justify-content: center; align-items: center; min-height: 100vh; }.container { background: white; padding: 30px; border-radius: 12px; box-shadow: 0 4px 15px rgba(0,0,0,0.08); max-width: 500px; width: 100%; }h1 { color: #1e3a8a; margin-top: 0; font-size: 22px; text-align: center; margin-bottom: 5px; }p { color: #64748b; text-align: center; margin-bottom: 25px; font-size: 14px; }input, button { width: 100%; padding: 12px; margin: 10px 0; border-radius: 6px; font-size: 15px; box-sizing: border-box; }input { border: 1px solid #cbd5e1; background: #fff; }.btn-save { background-color: #10b981; color: white; border: none; cursor: pointer; font-weight: bold; }.btn-save:hover { background-color: #059669; }.back-link { display: inline-block; margin-bottom: 15px; color: #2563eb; text-decoration: none; font-size: 14px; font-weight: bold; padding: 8px 12px; background-color: #eff6ff; border-radius: 6px; }.back-link:hover { background-color: #dbeafe; }label { font-weight: bold; color: #475569; font-size: 14px; }⬅️ Volver al Panel Admin👤 Ficha de Alta de PersonalIntroduce los datos para incorporar al trabajador en el sistemaNombre Completo:Puesto de Trabajo:Asignación de Turno (Escribe a mano):💾 Confirmar y Grabar Alta```Ficha de Modificación (editar.html)```htmlModificar Ficha de Empleadobody { font-family: 'Segoe UI', Arial, sans-serif; background-color: #f4f6f9; margin: 0; padding: 20px; display: flex; justify-content: center; align-items: center; min-height: 100vh; }.container { background: white; padding: 30px; border-radius: 12px; box-shadow: 0 4px 15px rgba(0,0,0,0.08); max-width: 500px; width: 100%; }h1 { color: #1e3a8a; margin-top: 0; font-size: 22px; text-align: center; margin-bottom: 5px; }p { color: #64748b; text-align: center; margin-bottom: 25px; font-size: 14px; }input, button { width: 100%; padding: 12px; margin: 10px 0; border-radius: 6px; font-size: 15px; box-sizing: border-box; }input { border: 1px solid #cbd5e1; background: #fff; }.btn-save { background-color: #0ea5e9; color: white; border: none; cursor: pointer; font-weight: bold; }.btn-save:hover { background-color: #0284c7; }.back-link { display: inline-block; margin-bottom: 15px; color: #2563eb; text-decoration: none; font-size: 14px; font-weight: bold; padding: 8px 12px; background-color: #eff6ff; border-radius: 6px; }.back-link:hover { background-color: #dbeafe; }label { font-weight: bold; color: #475569; font-size: 14px; }⬅️ Cancelar y Volver✏️ Modificar Ficha de EmpleadoEdita los campos del trabajador seleccionadoNombre Completo:Puesto de Trabajo:Asignación de Turno (Escribe a mano):💾 Guardar Cambios en Servidor```Plantilla de Reporte PDF (reporte_pdf.html)```htmlReporte de Asistenciabody { font-family: Arial, sans-serif; color: #333; padding: 20px; line-height: 1.5; }.header { text-align: center; border-bottom: 3px solid #1e3a8a; padding-bottom: 10px; margin-bottom: 30px; }.header h1 { color: #1e3a8a; margin: 0; font-size: 26px; }.info-box { background: #f8fafc; border: 1px solid #cbd5e1; padding: 15px; border-radius: 6px; margin-bottom: 30px; }.info-box table { width: 100%; }.info-box td { padding: 5px; font-size: 15px; }h2 { color: #475569; font-size: 18px; margin-bottom: 10px; }table.records { width: 100%; border-collapse: collapse; margin-top: 10px; }table.records th, table.records td { padding: 10px; text-align: left; border-bottom: 1px solid #cbd5e1; font-size: 13px; }table.records th { background-color: #f1f5f9; color: #475569; font-weight: bold; }.footer { text-align: center; margin-top: 5px; font-size: 11px; color: #94a3b8; position: fixed; bottom: 0; width: 100%; }EXPEDIENTE DE ASISTENCIA Y CONTROL HORARIODocumento Oficial de Registro Generalizado👤 Datos del Trabajador📋 Historial de Entradas y Salidas de JornadaDocumento emitido y processed de manera automatizada desde el Servidor de Seguridad Rocky Linux Enterprise / Red Hat.
