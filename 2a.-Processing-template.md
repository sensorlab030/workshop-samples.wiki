# Import WebSockets

In Processing > Sketch > Import Library > Add Library

# Template
    import websockets.*;

    WebsocketClient wsc;
    float sensorData;
    
    void setup(){
      size(1080,1080);
      wsc = new WebsocketClient(this, "ws://localhost:9001");
    }
    
    void draw(){
      println(sensorData);
    }
    
    void webSocketEvent(String msg){
      JSONObject json = parseJSONObject(msg);
      sensorData = json.getFloat("sensor_0");
    }

    void keyPressed() {
     save(hour() + "-" + minute()+ "-" + second() + ".png");
    }