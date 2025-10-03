# Laporan-IoT-Ultrasonic-LED

Nama | NRP
--- | ---
Balqis Sani Sabillah| 5027241002
Erlinda Annisa Zahra | 5027241108


## Langkah langkah untuk membuat Sensor ultrasonic dan LED

Membuat sebuah rangkaian yang terdiri dari 1 buah ESP32, 1 buah LED dan 1 buah sensor ultrasonic. Dimana memiliki syarat bahwa saat jarak yang diukur oleh sensor ultrasonik < 10 maka LED akan membuat respon lampu berkedip. Lalu akan mengirim data jarak yang diukur oleh sensor ultrasonik ke ThingSpeak.

Langkah pertama kita membuat rangkaian terlebih dahulu. Dimana kita merangkai 2 sensor yaitu ultrasonic dan LED.
#### Rangkain Sensor Ultrasonic
#### Rangkain LED

Setelah selesai merakit 2 rangkaian tersebut. Kita melakukan instal aplikasi Arduino IDE
1. kita download [ARDUINO IDE](https://www.arduino.cc/en/software).

2. Setelah menjalankan installer, klik pada pilihan "I Agree"

    <img width="570" height="392" alt="image" src="https://github.com/user-attachments/assets/30001bde-d0b9-4aca-97d5-6cee3605a0c1" />
   
4. Pilih semua opsi, dan klik next
 
  <img width="591" height="409" alt="image" src="https://github.com/user-attachments/assets/f21e69a3-e282-4a71-a04d-47d1f4c3690c" />
  
4. Pilih Folder

    <img width="579" height="399" alt="image" src="https://github.com/user-attachments/assets/e42d8bdf-7262-4ada-b5f2-af82b1aa72b0" />
   
6. Tunggu hinga proses ekstrak selesai

    <img width="468" height="330" alt="image" src="https://github.com/user-attachments/assets/5eb5bd83-dfa9-448f-b012-5e9431f53c35" />

7. Pada proses instalasi berlangsung akan muncul pilihan untuk install driver, 
klik tombol “Install

  <img width="666" height="218" alt="image" src="https://github.com/user-attachments/assets/f2b1f1a9-a669-4ec8-b90b-54f0345989da" />

7. Proses instalasi selesai, klik close

   <img width="452" height="313" alt="image" src="https://github.com/user-attachments/assets/ac7517d4-7cf9-4f1c-bf7b-35e3b48d8416" />

9. Buka Arduino IDE
   
   <img width="1920" height="1027" alt="image" src="https://github.com/user-attachments/assets/08f10c8b-bebf-4d31-b03b-787703407709" />

Setelah sudah berhasil download maka langkah selanjutnya set up Arduino IDE terlebih dahulu.
1. Pada Arduino IDE pada menu File > Preference, tambahkan 
https://dl.espressif.com/dl/package_esp32_index.json di “Additional Board 
Manager URLs”
<img width="698" height="533" alt="image" src="https://github.com/user-attachments/assets/203c6144-a937-431f-9f47-af0b948a1760" />

2. Lalu buka board manager pada menu Tools > Board > Boards Manager
  <img width="609" height="441" alt="image" src="https://github.com/user-attachments/assets/b9322100-f429-4983-b861-338b92a79fdd" />

3. Lakukan pencarian esp32 dan Arduino AVR. lalu klik install

   <img width="297" height="235" alt="image" src="https://github.com/user-attachments/assets/724eb425-4f61-43d0-a461-fb7b87acb9f7" />

   <img width="281" height="253" alt="image" src="https://github.com/user-attachments/assets/266cd591-be6f-4e36-83d2-d56cc72bd5b4" />

5. Pilih Port yang sesuai dengan port pada device manager (COM port)
   <img width="624" height="526" alt="image" src="https://github.com/user-attachments/assets/bf4ff0b8-588c-4d82-a968-9eec79a18926" />

Setelah selesai set up Arduino IDE. Kita melakukan membuat akun di [ThingSpeak](https://thingspeak.mathworks.com/channels). Selanjutnya untuk membuat project ini, bisa membuat akun terlebih dahulu pada website tersebut. 
1. Kunjungi Website ThingSpeak
   <img width="1829" height="774" alt="image" src="https://github.com/user-attachments/assets/ddbce213-e185-4e49-a550-f79a14784fa8" />
2. Setelah mendaftar dan login, membuat Channel baru dengan cara menekan tombol "New Channel" yang nantinya ini digunakan untuk menampilkan data yang dikirim dari perangkat-perangkat sensor yang terhubung ke internet.
   <img width="1908" height="864" alt="image" src="https://github.com/user-attachments/assets/99cd8b66-b1d1-42b7-9d37-1c9f48d61f4d" />

Setelah membuat akun ThingSpeak. Kita membuat kode yang akan dimasukkan ke Arduino IDE dan mengirim data ke ThingSpeak. 
## Kode Ultrasonic dan LED

    #include <WiFi.h>
    #include <HTTPClient.h>
    
    // --- Konfigurasi WiFi ---
    const char* ssid = "Pokemonnn";       // Ganti dengan SSID WiFi kamu
    const char* password = "mylove123";    // Ganti dengan password WiFi kamu
    
    // --- Konfigurasi ThingSpeak ---
    String apiKey = "ROUEUEUSPVJAB21J";       // Ganti dengan Write API Key ThingSpeak kamu
    const char* server = "http://api.thingspeak.com/update";
    
    // --- Pin Ultrasonic ---
    const int trigPin = 13;
    const int echoPin = 12;
    
    // --- Pin LED ---
    #define LED_red 15
    
    // --- Konstanta Ultrasonic ---
    #define SOUND_SPEED 0.034
    long duration;
    float distanceCm;
    
    void setup() {
      Serial.begin(9600);
    
      pinMode(trigPin, OUTPUT);
      pinMode(echoPin, INPUT);
      pinMode(LED_red, OUTPUT);
    
      // --- Koneksi WiFi ---
      Serial.print("Connecting to ");
      Serial.println(ssid);
      WiFi.begin(ssid, password);
    
      while (WiFi.status() != WL_CONNECTED) {
        delay(500);
        Serial.print(".");
      }
    
      Serial.println("");
      Serial.println("WiFi connected");
    }
    
    void loop() {
      // --- Hitung jarak ---
      digitalWrite(trigPin, LOW);
      delayMicroseconds(2);
    
      digitalWrite(trigPin, HIGH);
      delayMicroseconds(10);
      digitalWrite(trigPin, LOW);
    
      duration = pulseIn(echoPin, HIGH);
      distanceCm = duration * SOUND_SPEED / 2;
    
      Serial.print("Distance (cm): ");
      Serial.println(distanceCm);
    
      // --- Kontrol LED ---
      if (distanceCm < 10) {
        digitalWrite(LED_red, HIGH);
        delay(200);
        digitalWrite(LED_red, LOW);
        delay(200);
      } else {
        digitalWrite(LED_red, LOW);
      }
    
      // --- Kirim data ke ThingSpeak ---
      if (WiFi.status() == WL_CONNECTED) {
        HTTPClient http;
        String url = String(server) + "?api_key=" + apiKey + "&field1=" + String(distanceCm);
        http.begin(url);
    
        int httpCode = http.GET();
        if (httpCode > 0) {
          Serial.println("Data sent to ThingSpeak");
        } else {
          Serial.println("Error sending data");
        }
        http.end();
      } else {
        Serial.println("WiFi Disconnected");
      }
    
      delay(2000); // delay supaya tidak terlalu sering update
    }

Setelah sudah membuat code bisa langsung dijalankan ke dalam Arduino IDE. Dimana nanti akan memberikan hasil.

Hasil dari ThingSpeak:

![arduino led](https://github.com/user-attachments/assets/1e62215d-14fb-46ae-9a6c-f9c2ce871e31)

Hasil dari Arduino Uno:

## Rangkaian ## 

- Mikrokontroler (ESO32)
![Image](https://github.com/user-attachments/assets/fd38512b-5435-4e09-8513-f557a8b60eff)

- Sensor Ultrasonic

![Image](https://github.com/user-attachments/assets/e561f3c2-438c-48bb-baea-2547538cc7ff)

- LED

![Image](https://github.com/user-attachments/assets/29af1b09-c975-4593-ba1a-e01cbcf3f163)

- Motor Servo

![Image](https://github.com/user-attachments/assets/3d7a7525-2374-44fb-b5c2-55bfc8f090ba)

- Rangkaian Full

![Image](https://github.com/user-attachments/assets/50578756-a935-479e-9d8e-dd1c8b5ee93c)

## Penjelasan ##
- Sensor Ultrasonic
  - 5V - VIN (esp32)
  - TRIG - IO13 (esp32)
  - ECHO - IO12 (eso32)
  -  GND - GND (esp32)
- Motor Servo
  - GND - GND 
  - 5V - 5V/VCC 
  - PWM - IO25 (esp32)
-LED
  - GND - GND
  - D4 - 1015 (esp32)

## Vodeo Simulasi ## 
https://github.com/user-attachments/assets/fe96f009-3ca2-43f0-9622-28f76cd09dce


