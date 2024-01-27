# UDPServer, UDPClient

```CSharp
class Test1
{

    static UDPServer server;
    static UDPClient client;

    public static void Main()
    {

        server = new UDPServer(1337);

        server.MessageReceived += OnMessageReceived;
        server.MessageReceivedError += OnMessageReceivedError;

        server.Start();

        client = new UDPClient();

        byte[] data = Encoding.ASCII.GetBytes("Hello world");
        client.SendMessage(data, "127.0.0.1", 1337);

        Thread.Sleep(5000);

        server.Stop();

    }

    static void OnMessageReceived(byte[] message)
    {
        Console.WriteLine("Message received " + BitConverter.ByteArrayToHexString(message));
    }

    static void OnMessageReceivedError(byte[] message)
    {
        Console.WriteLine("Message received ERROR " + BitConverter.ByteArrayToHexString(message));
    }

}
````

# UDPServer< T >, UDPClient< T >

```CSharp
[Serializable]
struct Data
{
    public int i;
}

class Test2
{

    static UDPServer<Data> server;
    static UDPClient<Data> client;

    public static void Main()
    {

        MessageTypeRegistry.Instance.RegisterMessageType(typeof(Data));

        server = new UDPServer<Data>(1337);

        server.MessageReceived += OnMessageReceived;
        server.MessageReceivedError += OnMessageReceivedError;

        server.Start();

        client = new UDPClient<Data>();

        Data data = new Data();
        data.i = 13;
        client.SendMessage(new Message<Data>(data), "127.0.0.1", 1337);

        Thread.Sleep(5000);

        server.Stop();

    }

    static void OnMessageReceived(Message<Data> message)
    {
        Console.WriteLine("Message received " + message.Content.i);
    }

    static void OnMessageReceivedError(byte[] message)
    {
        Console.WriteLine("Message received ERROR " + BitConverter.ByteArrayToHexString(message));
    }

}
```

# TCPServer, TCPClient

```CSharp
class Test3
{

    static TCPServer server;
    static TCPClient client;

    public static void Main()
    {

        server = new TCPServer(1337);

        server.maxReveiveSize = 32;
        server.MessageReceived += OnMessageReceived;
        server.MessageReceivedError += OnMessageReceivedError;

        server.Start();

        client = new TCPClient("127.0.0.1", 1337);
        client.MessageReceived += OnClientMessageReceived;
        client.Start();

        byte[] data = Encoding.ASCII.GetBytes("Hello world");
        client.SendMessageToServer(data);

        Thread.Sleep(5000);

        client.Stop();
        server.Stop();

    }

    static void OnMessageReceived(byte[] message, TcpClient client)
    {
        Console.WriteLine("Message received " + BitConverter.ByteArrayToHexString(message));
    }

    static void OnClientMessageReceived(byte[] message)
    {
        Console.WriteLine("Message received " + BitConverter.ByteArrayToHexString(message));
    }

    static void OnMessageReceivedError(byte[] message)
    {
        Console.WriteLine("Message received ERROR " + BitConverter.ByteArrayToHexString(message));
    }

}
```

# TCPServer< T >, TCPClient< T >

```CSharp
[Serializable]
struct Data
{
    public int i;
}

class Test4
{

    static TCPServer<Data> server;
    static TCPClient<Data> client;

    public static void Main()
    {

        MessageTypeRegistry.Instance.RegisterMessageType(typeof(Data));

        server = new TCPServer<Data>(1337);

        server.MessageReceived += OnMessageReceived;
        server.MessageReceivedError += OnMessageReceivedError;

        server.Start();

        client = new TCPClient<Data>("127.0.0.1", 1337);
        client.MessageReceived += OnClientMessageReceived;
        client.Start();

        Data data = new Data();
        data.i = 13;
        client.SendMessageToServer(new Message<Data>(data));

        Thread.Sleep(5000);

        client.Stop();
        server.Stop();

    }

    static void OnMessageReceived(Message<Data> message, TcpClient client)
    {
        Console.WriteLine("Message received " + message.Content.i);
    }

    static void OnClientMessageReceived(Message<Data> message)
    {
        Console.WriteLine("Message received " + message.Content.i);
    }

    static void OnMessageReceivedError(byte[] message)
    {
        Console.WriteLine("Message received Error" + BitConverter.ByteArrayToHexString(message));
    }

}
```