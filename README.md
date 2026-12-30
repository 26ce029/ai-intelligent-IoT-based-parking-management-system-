# ai-intelligent-IoT-based-parking-management-system-
An AI and IoT-based Intelligent Parking Management System automatically detects available parking spaces, monitors vehicle occupancy, and guides drivers to vacant slots in real time. It reduces traffic congestion, saves time and fuel, and improves parking efficiency through smart automation.

#define SLOT1 2
#define SLOT2 3
#define SLOT3 4

#define LED1 8
#define LED2 9
#define LED3 10

int threshold = 15;

void setup() {
  Serial.begin(9600);

  pinMode(SLOT1, INPUT);
  pinMode(SLOT2, INPUT);
  pinMode(SLOT3, INPUT);

  pinMode(LED1, OUTPUT);
  pinMode(LED2, OUTPUT);
  pinMode(LED3, OUTPUT);
}

void checkParking(int sensor, int led, int slot) {
  int distance = digitalRead(sensor);

  if (distance == HIGH) {
    digitalWrite(led, HIGH);
    Serial.print("Slot ");
    Serial.print(slot);
    Serial.println(": Occupied");
  }
  else {
    digitalWrite(led, LOW);
    Serial.print("Slot ");
    Serial.print(slot);
    Serial.println(": Available");
  }
}

void loop() {
  checkParking(SLOT1, LED1, 1);
  checkParking(SLOT2, LED2, 2);
  checkParking(SLOT3, LED3, 3);

  delay(1000);
}
