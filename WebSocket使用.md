# websock使用注意事项
1. websocket连接有两种方式，一种是ws(对应http)，一种是wss(对应https)
2. 创建连接 uri = URI.create(netUrl);
    client = new WebSocketClient(uri);
3. 使用wss崩溃的问题。
   安卓6.0之后，亲测直接正常使用没有问题。
   在安卓6.0之前，使用wss一定要添加认证，在connect之前调用。为了保险起见，建议wss都添加。

 ` private void initWssConfig(){`
        `AdLog.d(TAG,"== initWssConfig ==");`
        `SSLContext sslContext = null;`
        `try {`
            `sslContext = SSLContext.getInstance("TLS");`
        `} catch (NoSuchAlgorithmException e) {`
            `e.printStackTrace();`
        `}`
        `try {`
            `assert sslContext != null;`
            `sslContext.init(null, new TrustManager[]{`
                    `new X509TrustManager() {`

                        `@Override`
                        `public void checkClientTrusted(X509Certificate[] chain, String authType) {`
                            `AdLog.d(TAG,"checkClientTrusted");`
                        `}`
                        `@Override`
                        `public void checkServerTrusted(X509Certificate[] chain, String authType) {`
                            `AdLog.d(TAG,"checkServerTrusted");`
                        `}`
                        `@Override`
                        `public X509Certificate[] getAcceptedIssuers() {`
                            `return new X509Certificate[0];`
                        `}`
                    `}`
            `}, new SecureRandom());`
        `} catch (KeyManagementException e) {`
            `e.printStackTrace();`
        `}`
        `SSLSocketFactory factory = sslContext.getSocketFactory();`
        `client.setSocketFactory(factory);`
    `}`
