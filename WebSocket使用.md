# websock使用注意事项
1. websocket连接有两种方式，一种是ws(对应http)，一种是wss(对应https)
2. 创建连接 uri = URI.create(netUrl);
    client = new WebSocketClient(uri);
3. 使用wss崩溃的问题。
   安卓6.0之后，亲测直接正常使用没有问题。
   在安卓6.0之前，使用wss一定要添加认证，在connect之前调用。为了保险起见，建议wss都添加。
```
   private void initWssConfig(){
        SSLContext sslContext = null;
        try {
            sslContext = SSLContext.getInstance("TLS");
        } catch (NoSuchAlgorithmException e) {
            e.printStackTrace();
        }
        try {
            assert sslContext != null;
            sslContext.init(null, new TrustManager[]{
                    new X509TrustManager() {

                        @Override
                        public void checkClientTrusted(X509Certificate[] chain, String authType) {
                            AdLog.d(TAG,"checkClientTrusted");
                        }


                        @Override
                        public void checkServerTrusted(X509Certificate[] chain, String authType) {
                            AdLog.d(TAG,"checkServerTrusted");
                        }

                        @Override
                        public X509Certificate[] getAcceptedIssuers() {
                            return new X509Certificate[0];
                        }
                    }
            }, new SecureRandom());
        } catch (KeyManagementException e) {
            e.printStackTrace();
        }
        SSLSocketFactory factory = sslContext.getSocketFactory();
        client.setSocketFactory(factory);
    }
```
4. 使用中报错
> E/AndroidRuntime( 4058): java.lang.NoSuchMethodError: No virtual method setEndpointIdentificationAlgorithm(Ljava/lang/String;)V in class Ljavax/net/ssl/SSLParameters; or its super classes (declaration of 'javax.net.ssl.SSLParameters' appears in /system/framework/core-libart.jar)
> E/AndroidRuntime( 4058):        at org.java_websocket.a.b.a(WebSocketClient.java:528)
> E/AndroidRuntime( 4058):        at org.java_websocket.a.b.run(WebSocketClient.java:475)
> E/AndroidRuntime( 4058):        at java.lang.Thread.run(Thread.java:818)
  解决方式：
``` /**
     * If you want to target Android API lower 24, you should do the following:
     * Override protected void onSetSSLParameters(SSLParameters sslParameters) to not call
     * setEndpointIdentificationAlgorithm()
     * @param sslParameters sslParameters
     */
    @Override
    protected void onSetSSLParameters(SSLParameters sslParameters) {
        try {
            if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.N)
                super.onSetSSLParameters(sslParameters);
        } catch (Exception e) {
            e.printStackTrace();
        }
    } 
```