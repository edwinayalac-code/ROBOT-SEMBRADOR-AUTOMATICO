#include <Wire.h>
#include <LiquidCrystal_I2C.h>
#include <ESP32Servo.h>

// ==========================================
// CARRO SEMBRADOR ESP32
// 2 L298N + SERVO + LCD I2C
// ==========================================

LiquidCrystal_I2C lcd(0x27, 16, 2);

// Pines del motor del carro
constexpr int IN1_CARRO = 26;
constexpr int IN2_CARRO = 27;

// Pines del motor elevador
constexpr int IN3_ELEVADOR = 16;
constexpr int IN4_ELEVADOR = 17;

// Pines del motor taladro
constexpr int IN1_TALADRO = 13;
constexpr int IN2_TALADRO = 14;

// Pines de servomotor y pulsador de inicio
constexpr int PIN_SERVO = 18;
constexpr int BOTON = 19;

Servo servoTolva;

// ==========================================
// TIEMPOS DE OPERACIÓN (ms)
// ==========================================

constexpr unsigned long AVANCE_INICIAL = 2000;

constexpr unsigned long TIEMPO_BAJAR = 500;
constexpr unsigned long TIEMPO_TALADRAR = 2000;
constexpr unsigned long TIEMPO_SUBIR = 500;

constexpr unsigned long TIEMPO_ABRIR = 300;
constexpr unsigned long TIEMPO_CERRAR = 300;

constexpr unsigned long AVANCE_ENTRE_SEMILLAS = 3000;

// Ángulos de la tolva (servomotor)
constexpr int SERVO_CERRADO = 90;
constexpr int SERVO_ABIERTO = 0;

// ==========================================
// MÁQUINA DE ESTADOS
// ==========================================

enum Estado {
  ESPERANDO,
  AVANZANDO_INICIAL,
  BAJANDO_TALADRO,
  PERFORANDO,
  SUBIENDO_TALADRO,
  ABRIENDO_TOLVA,
  CERRANDO_TOLVA,
  AVANZANDO_SIGUIENTE
};

Estado estadoActual = ESPERANDO;
unsigned long tiempoEstado = 0;

// ==========================================
// FUNCIONES DE PANTALLA LCD
// ==========================================

void mostrarLCD(const char* linea1, const char* linea2) {
  lcd.clear();
  lcd.setCursor(0, 0);
  lcd.print(linea1);
  lcd.setCursor(0, 1);
  lcd.print(linea2);
}

// ==========================================
// CONTROL DE ACTUADORES
// ==========================================

// Motor del carro
void detenerCarro() {
  digitalWrite(IN1_CARRO, LOW);
  digitalWrite(IN2_CARRO, LOW);
}

void avanzarCarro() {
  digitalWrite(IN1_CARRO, HIGH);
  digitalWrite(IN2_CARRO, LOW);
}

// Motor elevador
void detenerElevador() {
  digitalWrite(IN3_ELEVADOR, LOW);
  digitalWrite(IN4_ELEVADOR, LOW);
}

void bajarTaladro() {
  digitalWrite(IN3_ELEVADOR, HIGH);
  digitalWrite(IN4_ELEVADOR, LOW);
}

void subirTaladro() {
  digitalWrite(IN3_ELEVADOR, LOW);
  digitalWrite(IN4_ELEVADOR, HIGH);
}

// Motor taladro
void detenerMotorTaladro() {
  digitalWrite(IN1_TALADRO, LOW);
  digitalWrite(IN2_TALADRO, LOW);
}

void encenderMotorTaladro() {
  digitalWrite(IN1_TALADRO, HIGH);
  digitalWrite(IN2_TALADRO, LOW);
}

// ==========================================
// TRANSICIÓN DE ESTADOS
// ==========================================

void cambiarEstado(Estado nuevoEstado) {
  estadoActual = nuevoEstado;
  tiempoEstado = millis();

  switch (estadoActual) {
    case ESPERANDO:
      detenerCarro();
      detenerElevador();
      detenerMotorTaladro();
      servoTolva.write(SERVO_CERRADO);
      mostrarLCD("CARRO SEMBRADOR", "ESPERANDO INICIO");
      Serial.println("ESPERANDO BOTON");
      break;

    case AVANZANDO_INICIAL:
      detenerElevador();
      detenerMotorTaladro();
      avanzarCarro();
      mostrarLCD("CARRO AVANZANDO", "TIEMPO: 2 SEG");
      Serial.println("AVANCE INICIAL");
      break;

    case BAJANDO_TALADRO:
      detenerCarro();
      detenerMotorTaladro();
      bajarTaladro();
      mostrarLCD("BAJANDO TALADRO", "TIEMPO: 0.5 SEG");
      Serial.println("BAJANDO TALADRO");
      break;

    case PERFORANDO:
      detenerElevador();
      encenderMotorTaladro();
      mostrarLCD("TALADRANDO...", "HACIENDO HOYO");
      Serial.println("TALADRANDO");
      break;

    case SUBIENDO_TALADRO:
      detenerMotorTaladro();
      subirTaladro();
      mostrarLCD("SUBIENDO TALADRO", "TIEMPO: 0.5 SEG");
      Serial.println("SUBIENDO TALADRO");
      break;

    case ABRIENDO_TOLVA:
      detenerElevador();
      detenerMotorTaladro();
      servoTolva.write(SERVO_ABIERTO);
      mostrarLCD("SOLTANDO SEMILLA", "TOLVA ABIERTA");
      Serial.println("SOLTANDO SEMILLA");
      break;

    case CERRANDO_TOLVA:
      servoTolva.write(SERVO_CERRADO);
      mostrarLCD("CERRANDO TOLVA", "SEMILLA LISTA");
      Serial.println("CERRANDO TOLVA");
      break;

    case AVANZANDO_SIGUIENTE:
      avanzarCarro();
      mostrarLCD("AVANCE SIGUIENTE", "TIEMPO: 3 SEG");
      Serial.println("AVANCE ENTRE SEMILLAS");
      break;
  }
}

// ==========================================
// CONFIGURACIÓN INICIAL
// ==========================================

void setup() {
  Serial.begin(115200);

  Wire.begin(21, 22);
  lcd.init();
  lcd.backlight();
  mostrarLCD("CARRO SEMBRADOR", "INICIANDO...");

  pinMode(IN1_CARRO, OUTPUT);
  pinMode(IN2_CARRO, OUTPUT);
  pinMode(IN3_ELEVADOR, OUTPUT);
  pinMode(IN4_ELEVADOR, OUTPUT);
  pinMode(IN1_TALADRO, OUTPUT);
  pinMode(IN2_TALADRO, OUTPUT);
  pinMode(BOTON, INPUT_PULLUP);

  servoTolva.setPeriodHertz(50);
  servoTolva.attach(PIN_SERVO, 500, 2400);
  servoTolva.write(SERVO_CERRADO);

  detenerCarro();
  detenerElevador();
  detenerMotorTaladro();

  Serial.println("============================");
  Serial.println("CARRO SEMBRADOR ESP32");
  Serial.println("BAJADA: 0.5 SEGUNDOS");
  Serial.println("SUBIDA: 0.5 SEGUNDOS");
  Serial.println("SERVO: 300 MS");
  Serial.println("============================");

  delay(1000);
  cambiarEstado(ESPERANDO);
}

// ==========================================
// BUCLE PRINCIPAL
// ==========================================

void loop() {
  unsigned long ahora = millis();

  // Antirrebote por software del pulsador
  static bool ultimaLectura = HIGH;
  static bool botonEstable = HIGH;
  static bool botonAnterior = HIGH;
  static unsigned long tiempoRebote = 0;

  bool lectura = digitalRead(BOTON);

  if (lectura != ultimaLectura) {
    ultimaLectura = lectura;
    tiempoRebote = ahora;
  }

  if (ahora - tiempoRebote >= 50) {
    botonEstable = lectura;
  }

  bool pulsacion = (botonAnterior == HIGH && botonEstable == LOW);
  botonAnterior = botonEstable;

  // Espera del botón de inicio
  if (estadoActual == ESPERANDO) {
    if (pulsacion) {
      Serial.println("INICIANDO SIEMBRA");
      cambiarEstado(AVANZANDO_INICIAL);
    }
    return;
  }

  // Secuencia automática de siembra
  switch (estadoActual) {
    case AVANZANDO_INICIAL:
      if (ahora - tiempoEstado >= AVANCE_INICIAL) {
        cambiarEstado(BAJANDO_TALADRO);
      }
      break;

    case BAJANDO_TALADRO:
      if (ahora - tiempoEstado >= TIEMPO_BAJAR) {
        cambiarEstado(PERFORANDO);
      }
      break;

    case PERFORANDO:
      if (ahora - tiempoEstado >= TIEMPO_TALADRAR) {
        cambiarEstado(SUBIENDO_TALADRO);
      }
      break;

    case SUBIENDO_TALADRO:
      if (ahora - tiempoEstado >= TIEMPO_SUBIR) {
        cambiarEstado(ABRIENDO_TOLVA);
      }
      break;

    case ABRIENDO_TOLVA:
      if (ahora - tiempoEstado >= TIEMPO_ABRIR) {
        cambiarEstado(CERRANDO_TOLVA);
      }
      break;

    case CERRANDO_TOLVA:
      if (ahora - tiempoEstado >= TIEMPO_CERRAR) {
        cambiarEstado(AVANZANDO_SIGUIENTE);
      }
      break;

    case AVANZANDO_SIGUIENTE:
      if (ahora - tiempoEstado >= AVANCE_ENTRE_SEMILLAS) {
        cambiarEstado(BAJANDO_TALADRO);
      }
      break;

    case ESPERANDO:
      break;
  }
}
