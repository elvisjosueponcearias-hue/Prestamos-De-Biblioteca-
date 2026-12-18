# Prestamos-De-Biblioteca Elvisjosue Lee Ponce Aias (2026-0367).
Aplicación en C# Windows Forms (frmPrestamos) para registrar préstamos de libros, calcular fecha límite y controlar devoluciones con mora de RD$25 por día de retraso usando DateTimePicker, ErrorProvider y MessageBox.

# Caso 3 – Préstamos de Biblioteca (`frmPrestamos`)

Nombre: Tu nombre completo
Matrícula: Tu matrícula

Descripción:

Aplicación de escritorio en C# Windows Forms (`frmPrestamos`) para registrar préstamos de libros, calcular la fecha límite, controlar devoluciones, aplicar mora de RD$25.00 por día de retraso y acumular el total de mora cobrada mediante `DateTimePicker`, `ErrorProvider` y `MessageBox`.

Entrada, Proceso y Salida:

Entrada: Nombre del estudiante (`txtEstudiante`), código de 4 dígitos (`txtCodigo`), título del libro (`txtTitulo`), cantidad de días (`txtDias` entre 1 y 15), fecha de préstamo (`dtpFechaPrestamo`) y fecha de devolución (`dtpDevolucion`).

Proceso: Validación de campos con `ErrorProvider`, cálculo de fecha límite (`fecha de préstamo + días`), bloqueo de datos al prestar, cálculo de días de retraso y mora (`RD$25 × días de retraso`), acumulación de mora y desbloqueo de campos al devolver.

Salida: Fecha límite, días de retraso, mora a pagar, acumulador de mora y alertas mediante `MessageBox`.

## Capturas de pantalla
<img width="1842" height="781" alt="image" src="https://github.com/user-attachments/assets/54d8e679-eeb7-4143-a0ce-ad4575166dc9" />
<img width="1757" height="792" alt="image" src="https://github.com/user-attachments/assets/e1e1c6bf-b4c0-468d-87f2-6f6b74dd0171" />
<img width="1737" height="847" alt="image" src="https://github.com/user-attachments/assets/e3f20674-35e0-4114-b146-de929bbb20c5" />
<img width="1441" height="677" alt="image" src="https://github.com/user-attachments/assets/efa3d77d-f4df-47fd-9a0d-b3e8c9c2ef12" />

