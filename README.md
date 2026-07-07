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

2. Motor Central del Servidor (app.py)pythonfrom flask import Flask, render_template, request, redirect, url_for, make_response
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
        return send_file(ruta_archivo, as_attachment=True)
    return "Error: El archivo de copia de seguridad no existe.", 404

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=8000, debug=True)
EOF


🎨 Diseños de Interfaz (templates/)Portada de Fichaje (index.html)html<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Control de Horarios - Rocky Linux</title>
    <style>
        body { font-family: 'Segoe UI', Arial, sans-serif; background-color: #f4f6f9; margin: 0; padding: 20px; display: flex; justify-content: center; align-items: center; min-height: 100vh; }
        .container { background: white; padding: 30px; border-radius: 12px; box-shadow: 0 4px 15px rgba(0,0,0,0.08); max-width: 500px; width: 100%; text-align: center; }
        h1 { color: #1e3a8a; margin-bottom: 5px; }
        p { color: #64748b; margin-bottom: 25px; }
        select, button { width: 100%; padding: 12px; margin: 10px 0; border-radius: 6px; font-size: 16px; box-sizing: border-box; }
        select { border: 1px solid #cbd5e1; background: #fff; font-weight: 500; color: #334155; }
        .btn-in { background-color: #10b981; color: white; border: none; cursor: pointer; font-weight: bold; }
        .btn-in:hover { background-color: #059669; }
        .btn-out { background-color: #ef4444; color: white; border: none; cursor: pointer; font-weight: bold; }
        .btn-out:hover { background-color: #dc2626; }
        .alert { padding: 12px; border-radius: 6px; margin-bottom: 15px; font-weight: bold; }
        .success { background-color: #d1fae5; color: #065f46; border: 1px solid #a7f3d0; }
    </style>
</head>
<body>
    <div class="container">
        <h1>⏱️ Control de Asistencia</h1>
        <p>Software de fichaje ejecutado en Red Hat</p>

        {% if mensaje %}
            <div class="alert success">{{ mensaje }}</div>
        {% endif %}

        <form action="/fichar" method="POST">
            <label for="empleado" style="display:block; text-align:left; font-weight:bold; color:#475569; margin-bottom: 5px;">Selecciona tu nombre:</label>
            <select name="empleado_id" id="empleado" required>
                {% for emp in empleados %}
                    <option value="{{ emp['id'] }}">{{ emp['nombre'] }} — ({{ emp['rol'] }})</option>
                {% endfor %}
            </select>

            <button type="submit" name="accion" value="entrada" class="btn-in">🛫 Fichar Entrada</button>
            <button type="submit" name="accion" value="salida" class="btn-out">🛬 Fichar Salida</button>
        </form>
    </div>
</body>
</html>


Panel de Control del Administrador (admin.html)html<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Panel de Administración</title>
    <style>
        body { font-family: 'Segoe UI', Arial, sans-serif; background-color: #f4f6f9; margin: 0; padding: 20px; display: flex; justify-content: center; }
        .container { background: white; padding: 30px; border-radius: 12px; box-shadow: 0 4px 15px rgba(0,0,0,0.08); max-width: 900px; width: 100%; }
        h1 { color: #1e3a8a; margin-top: 0; font-size: 24px; text-align: center; }
        .header-actions { display: flex; justify-content: space-between; align-items: center; margin-bottom: 20px; }
        .btn-blue { background-color: #2563eb; color: white; border: none; padding: 10px 18px; border-radius: 6px; font-weight: bold; cursor: pointer; text-decoration: none; font-size: 14px; }
        .btn-blue:hover { background-color: #1d4ed8; }
        .btn-green { background-color: #10b981; color: white; border: none; padding: 10px 18px; border-radius: 6px; font-weight: bold; cursor: pointer; text-decoration: none; font-size: 14px; margin-right: 10px; }
        .btn-green:hover { background-color: #059669; }
        
        .btn-action { padding: 5px 10px; border-radius: 4px; cursor: pointer; text-decoration: none; font-size: 12px; font-weight: bold; display: inline-block; margin-right: 4px; }
        .btn-edit { background-color: #0ea5e9; color: white; }
        .btn-edit:hover { background-color: #0284c7; }
        .btn-pdf { background-color: #10b981; color: white; }
        .btn-pdf:hover { background-color: #059669; }
        .btn-danger { background-color: #ef4444; color: white; }
        .btn-danger:hover { background-color: #dc2626; }

        .alert { padding: 12px; border-radius: 6px; margin-bottom: 15px; font-weight: bold; text-align: center; background-color: #d1fae5; color: #065f46; }
        .back-link { color: #64748b; text-decoration: none; font-size: 14px; font-weight: 500; }
        h2 { color: #334155; font-size: 18px; margin-top: 30px; margin-bottom: 10px; padding-bottom: 5px; border-bottom: 2px solid #e2e8f0; }
        table { width: 100%; border-collapse: collapse; margin-bottom: 20px; font-size: 14px; }
        th, td { padding: 12px; text-align: left; border-bottom: 1px solid #e2e8f0; }
        th { background-color: #f8fafc; color: #475569; font-weight: bold; }
        .text-muted { color: #94a3b8; }
    </style>
</head>
<body>
    <div class="container">
        <div class="header-actions">
            <a href="/" class="back-link">⬅️ Ver Pantalla de Fichaje</a>
            <div>
                <a href="/historial" class="btn-green">📋 Ver Historial Horarios</a>
                <a href="/alta" class="btn-blue">👤 Registrar Nuevo Trabajador</a>
            </div>
        </div>
        
        <h1>⚙️ Panel de Control del Administrador</h1>
        <p>Gestión exclusiva de altas, bajas, modificaciones y reportes impresos</p>

        {% if mensaje %}
            <div class="alert">{{ mensaje }}</div>
        {% endif %}

        <h2>👥 Plantilla Activa</h2>
        <table>
            <thead>
                <tr>
                    <th>ID</th>
                    <th>Nombre</th>
                    <th>Puesto</th>
                    <th>Turno Asignado</th>
                    <th>Acciones de Gestión</th>
                </tr>
            </thead>
            <tbody>
                {% for emp in activos %}
                <tr>
                    <td>{{ emp['id'] }}</td>
                    <td><strong>{{ emp['nombre'] }}</strong></td>
                    <td>{{ emp['rol'] }}</td>
                    <td>{{ emp['turno'] }}</td>
                    <td>
                        <a href="/editar/{{ emp['id'] }}" class="btn-action btn-edit">✏️ Editar</a>
                        <a href="/pdf/{{ emp['id'] }}" target="_blank" class="btn-action btn-pdf">🖨️ PDF / Imprimir</a>
                        <a href="/baja_empleado/{{ emp['id'] }}" class="btn-action btn-danger" onclick="return confirm('¿Seguro que deseas dar de baja a este trabajador?')">❌ Baja</a>
                    </td>
                </tr>
                {% endfor %}
            </tbody>
        </table>

        <h2 style="color: #ef4444;">📉 Historial de Personal de Baja</h2>
        <table>
            <thead>
                <tr>
                    <th>ID</th>
                    <th>Nombre</th>
                    <th>Puesto Histórico</th>
                    <th>Acciones</th>
                </tr>
            </thead>
            <tbody>
                {% for emp in bajas %}
                <tr style="background-color: #fff1f2;">
                    <td class="text-muted">{{ emp['id'] }}</td>
                    <td class="text-muted"><del>{{ emp['nombre'] }}</del></td>
                    <td class="text-muted">{{ emp['rol'] }}</td>
                    <td>
                        <a href="/pdf/{{ emp['id'] }}" target="_blank" class="btn-action btn-pdf">🖨️ Ver Historial PDF</a>
                        <span style="color: #b91c1c; font-weight: bold; background: #ffe4e6; padding: 3px 8px; border-radius: 4px; font-size: 11px;">BAJA</span>
                    </td>
                </tr>
                {% else %}
                <tr>
                    <td colspan="4" style="text-align: center; color: #94a3b8;">No hay registros de bajas en el sistema.</td>
                </tr>
                {% endfor %}
            </tbody>
        </table>
    </div>
</body>
</html>

Ficha de Alta (alta.html)html<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ficha de Alta - Nuevo Trabajador</title>
    <style>
        body { font-family: 'Segoe UI', Arial, sans-serif; background-color: #f4f6f9; margin: 0; padding: 20px; display: flex; justify-content: center; align-items: center; min-height: 100vh; }
        .container { background: white; padding: 30px; border-radius: 12px; box-shadow: 0 4px 15px rgba(0,0,0,0.08); max-width: 500px; width: 100%; }
        h1 { color: #1e3a8a; margin-top: 0; font-size: 22px; text-align: center; margin-bottom: 5px; }
        p { color: #64748b; text-align: center; margin-bottom: 25px; font-size: 14px; }
        input, button { width: 100%; padding: 12px; margin: 10px 0; border-radius: 6px; font-size: 15px; box-sizing: border-box; }
        input { border: 1px solid #cbd5e1; background: #fff; }
        .btn-save { background-color: #10b981; color: white; border: none; cursor: pointer; font-weight: bold; }
        .btn-save:hover { background-color: #059669; }
        .back-link { display: inline-block; margin-bottom: 15px; color: #2563eb; text-decoration: none; font-size: 14px; font-weight: bold; padding: 8px 12px; background-color: #eff6ff; border-radius: 6px; }
        .back-link:hover { background-color: #dbeafe; }
        label { font-weight: bold; color: #475569; font-size: 14px; }
    </style>
</head>
<body>
    <div class="container">
        <a href="/admin" class="back-link">⬅️ Volver al Panel Admin</a>
        <h1>👤 Ficha de Alta de Personal</h1>
        <p>Introduce los datos para incorporar al trabajador en el sistema</p>

        <form action="/agregar_empleado" method="POST" onsubmit="return confirm('¿Estás seguro de que deseas dar de alta a este nuevo trabajador con estos datos?');">
            <label>Nombre Completo:</label>
            <input type="text" name="nombre" placeholder="Nombre y Apellidos" required>
            
            <label>Puesto de Trabajo:</label>
            <input type="text" name="rol" placeholder="Ej. Operario, Supervisor, Técnico" required>
            
            <label>Asignación de Turno (Escribe a mano):</label>
            <input type="text" name="turno" placeholder="Ej. Lunes a Viernes (08:30 - 17:00)" required>
            
            <button type="submit" class="btn-save">💾 Confirmar y Grabar Alta</button>
        </form>
    </div>
</body>
</html>


Ficha de Modificación (editar.html)html<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Modificar Ficha de Empleado</title>
    <style>
        body { font-family: 'Segoe UI', Arial, sans-serif; background-color: #f4f6f9; margin: 0; padding: 20px; display: flex; justify-content: center; align-items: center; min-height: 100vh; }
        .container { background: white; padding: 30px; border-radius: 12px; box-shadow: 0 4px 15px rgba(0,0,0,0.08); max-width: 500px; width: 100%; }
        h1 { color: #1e3a8a; margin-top: 0; font-size: 22px; text-align: center; margin-bottom: 5px; }
        p { color: #64748b; text-align: center; margin-bottom: 25px; font-size: 14px; }
        input, button { width: 100%; padding: 12px; margin: 10px 0; border-radius: 6px; font-size: 15px; box-sizing: border-box; }
        input { border: 1px solid #cbd5e1; background: #fff; }
        .btn-save { background-color: #0ea5e9; color: white; border: none; cursor: pointer; font-weight: bold; }
        .btn-save:hover { background-color: #0284c7; }
        .back-link { display: inline-block; margin-bottom: 15px; color: #2563eb; text-decoration: none; font-size: 14px; font-weight: bold; padding: 8px 12px; background-color: #eff6ff; border-radius: 6px; }
        .back-link:hover { background-color: #dbeafe; }
        label { font-weight: bold; color: #475569; font-size: 14px; }
    </style>
</head>
<body>
    <div class="container">
        <a href="/admin" class="back-link">⬅️ Cancelar y Volver</a>
        <h1>✏️ Modificar Ficha de Empleado</h1>
        <p>Edita los campos del trabajador seleccionado</p>

        <form action="/actualizar_empleado" method="POST" onsubmit="return confirm('¿Confirmas que deseas sobrescribir y guardar las modificaciones de este empleado en el servidor?');">
            <input type="hidden" name="id" value="{{ empleado['id'] }}">

            <label>Nombre Completo:</label>
            <input type="text" name="nombre" value="{{ empleado['nombre'] }}" required>
            
            <label>Puesto de Trabajo:</label>
            <input type="text" name="rol" value="{{ empleado['rol'] }}" required>
            
            <label>Asignación de Turno (Escribe a mano):</label>
            <input type="text" name="turno" value="{{ empleado['turno'] }}" required>
            
            <button type="submit" class="btn-save">💾 Guardar Cambios en Servidor</button>
        </form>
    </div>
</body>
</html>


Plantilla de Reporte PDF (reporte_pdf.html)html<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Reporte de Asistencia</title>
    <style>
        body { font-family: Arial, sans-serif; color: #333; padding: 20px; line-height: 1.5; }
        .header { text-align: center; border-bottom: 3px solid #1e3a8a; padding-bottom: 10px; margin-bottom: 30px; }
        .header h1 { color: #1e3a8a; margin: 0; font-size: 26px; }
        .info-box { background: #f8fafc; border: 1px solid #cbd5e1; padding: 15px; border-radius: 6px; margin-bottom: 30px; }
        .info-box table { width: 100%; }
        .info-box td { padding: 5px; font-size: 15px; }
        h2 { color: #475569; font-size: 18px; margin-bottom: 10px; }
        table.records { width: 100%; border-collapse: collapse; margin-top: 10px; }
        table.records th, table.records td { padding: 10px; text-align: left; border-bottom: 1px solid #cbd5e1; font-size: 13px; }
        table.records th { background-color: #f1f5f9; color: #475569; font-weight: bold; }
        .footer { text-align: center; margin-top: 5px; font-size: 11px; color: #94a3b8; position: fixed; bottom: 0; width: 100%; }
    </style>
</head>
<body>
    <div class="header">
        <h1>EXPEDIENTE DE ASISTENCIA Y CONTROL HORARIO</h1>
        <p>Documento Oficial de Registro Generalizado</p>
    </div>

    <div class="info-box">
        <h2>👤 Datos del Trabajador</h2>
        <table>
            <tr>
                <td><strong>Código ID:</strong> #{{ empleado['id'] }}</td>
                <td><strong>Estado Laboral:</strong> {% if empleado['activo'] == 1 %}ACTIVO{% else %}BAJA EN SISTEMA{% endif %}</td>
            </tr>
            <tr>
                <td><strong>Nombre Completo:</strong> {{ empleado['nombre'] }}</td>
                <td><strong>Puesto / Cargo:</strong> {{ empleado['rol'] }}</td>
            </tr>
            <tr>
                <td colspan="2"><strong>Turno de Trabajo Asignado:</strong> {{ empleado['turno'] }}</td>
            </tr>
        </table>
    </div>

    <h2>📋 Historial de Entradas y Salidas de Jornada</h2>
    <table class="records">
        <thead>
            <tr>
                <th>Fecha de Jornada</th>
                <th>Hora Marcada Entrada</th>
                <th>Hora Marcada Salida</th>
            </tr>
        </thead>
        <tbody>
            {% for fic in fichajes %}
            <tr>
                <td>{{ fic['fecha'] }}</td>
                <td>{{ fic['entrada'] if fic['entrada'] else '--:--:--' }}</td>
                <td>{{ fic['salida'] if fic['salida'] else '--:--:--' }}</td>
            </tr>
            {% else %}
            <tr>
                <td colspan="3" style="text-align: center; color: #94a3b8;">No constan marcajes de horarios registrados para este empleado.</td>
            </tr>
            {% endfor %}
        </tbody>
    </table>

    <div class="footer">
        Documento emitido y procesado de manera automatizada desde el Servidor de Seguridad Rocky Linux Enterprise / Red Hat.
    </div>
</body>
</html>



