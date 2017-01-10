Trabajo en la placa.
**### INICIO**
I got my Yun and DHT11 sensor properly connected with a remote MySQL database.

Now I would like to keep data (temperature & humidity) first in yun, in the database SQLite. I have installed Data Base inside the "databases" dir in Yun. I would like send each "x time" to the remote MysQl and at the same time input in the SQLite local yun. This is for two reasons, the first by saving energy and the second by security so that no data is lost if there is a power failure or power.

As I said, the sketch-making parameters and sending to remote mysql works correctly.

The database have called DHT11
The table have called dht11cliente1
The table and the SQLite I created three records, one is a timestamp SQlite works correctly, the second is "temperature" and the third is "humidity"


I need to know how to enter automatically SQLite these two parameters simultaneously and automatically send them to remote MySQL. I think to the income of local SQlite parameters Yun is not necessary to create any web service with PHP.


I put the code of the remote sensor connection if anyone can help me complete it by inserting SQlite parameters.

Regards and thank you very much in advance.
Oscar

Code
____
#include <Bridge.h>
#include <HttpClient.h>
#include <YunClient.h>
#include <YunServer.h>
#include <DHT.h>
 
#define DHTPIN 2     // pin de salida
#define DHTTYPE DHT11   // DHT 11

DHT dht(DHTPIN, DHTTYPE);

void setup() {
  
  Bridge.begin();
  Serial.begin(9600);
  Serial.println("DHT11 test!");

dht.begin();
while(!Serial);

}
void loop() {
// Initialize the client library
  HttpClient client;
int h = dht.readHumidity();
int t = dht.readTemperature();


// Make a HTTP request:
//char buffer[90];//no se, no he contado

client.get(String("http://wi-sen.esy.es/dht11/sensorarduino.php?temperature=") + t + String("&humidity=") + h);

//client.get(buffer);


  if (isnan(t) || isnan(h)) {
    Serial.println("Failed to read from DHT");
  } else {
    Serial.print("Humidity: ");
    Serial.print(h);
    Serial.print(" %\t");
    Serial.print("Temperature: ");
    Serial.print(t);
    Serial.println(" *C");
  }
 delay(10000);   
Serial.flush();
_____________________________
Respuesta
