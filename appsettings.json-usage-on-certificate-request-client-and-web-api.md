* using the appsettings.json in the WinUI certificate request client to connect to a specific api 


~~~json
{
  "APIHost": {
    "URI": "http://data01.cool.ice.corp.com:5301"
  }
}

~~~

~~~c#
using Microsoft.Extensions.Configuration;

public sealed partial class MainWindow : Window
{
    private static readonly HttpClient _httpClient;

    static MainWindow()
    {
        var config = new ConfigurationBuilder()
            .SetBasePath(AppContext.BaseDirectory)
            .AddJsonFile("appsettings.json", optional: false)
            .Build();

        var apiHost = config["APIHost:URI"] ?? "https://localhost:5301";

        _httpClient = new HttpClient
        {
            BaseAddress = new Uri(apiHost),
            Timeout = TimeSpan.FromSeconds(10)
        };
    }

~~~

* using the appsettings.json in the ASP Net API to listen to a specific port and to configure the connection string

~~~json
{
  "ListeningPort": 5301,
  "Certificate": {
    "StoreName": "My",
    "Thumbprint": ""
  },
  "ConnectionStrings": {
    "Default": "Data Source=DATA01\\SQLPKI;Initial Catalog=CADB;Integrated Security=True;Encrypt=False"
  },
  "AllowedHosts": "*"
}

~~~

program.cs file
~~~c#

builder.Host.UseWindowsService();

builder.WebHost.ConfigureKestrel((context, options) =>
{
    var port = context.Configuration.GetValue<int>("ListeningPort", 5301);
    options.ListenAnyIP(port, listenOptions =>
    {
        var certConfig = context.Configuration.GetSection("Certificate");
        var storeName = certConfig.GetValue<string>("StoreName");
        var thumbprint = certConfig.GetValue<string>("Thumbprint");

        if (!string.IsNullOrEmpty(storeName) && !string.IsNullOrEmpty(thumbprint))
        {
            listenOptions.UseHttps(httpsOptions =>
            {
                var store = new System.Security.Cryptography.X509Certificates.X509Store(
                    storeName, System.Security.Cryptography.X509Certificates.StoreLocation.LocalMachine);
                store.Open(System.Security.Cryptography.X509Certificates.OpenFlags.ReadOnly);
                var certs = store.Certificates.Find(
                    System.Security.Cryptography.X509Certificates.X509FindType.FindByThumbprint, thumbprint, false);
                store.Close();

                if (certs.Count == 0)
                    throw new InvalidOperationException($"Certificate with thumbprint '{thumbprint}' not found in store '{storeName}'.");

                httpsOptions.ServerCertificate = certs[0];
            });
        }
    });
});
~~~

The web api runs as a service on a different machine and needs to be registered using

sc.exe create CertificateManager binPath="C:\<path>\CertificateManager.exe"


* using the appsettings.json in the Web Interface

~~~json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "ConnectionStrings": {
    "Default": "Data Source=DATA01\\PKIDB;Initial Catalog=CADB;Integrated Security=True;Encrypt=False;TrustServerCertificate=True"
  },
  "CAOptions": [ "SECURECA01", "SECURECA02", "Extern" ],
  "Roles": {
    "Admin": "S-1-5-21-2929227129-1311530288-1441055533-512"
  },
  "AllowedHosts": "*"
}
~~~

e.g. the CAOptions are read as Singleton ( applicationwide state ) in the program.cs

~~~c#
builder.Services.AddSingleton<CAOptionsService>();
~~~

which references a class to read the options

~~~c#
namespace CertificateManager.Services;

public class CAOptionsService
{
    public string[] Options { get; }
    public string Default => Options.Length > 0 ? Options[0] : string.Empty;

    public CAOptionsService(IConfiguration configuration)
    {
        Options = configuration.GetSection("CAOptions").Get<string[]>() ?? [];
    }
}
~~~

In the razor pages the class is referenced and used afterwards

~~~c#
@inject CAOptionsService CAOptionsService

@code {
    private string[] _caOptions = [];
    public string CAOption { get; set; } = string.Empty;

    protected override void OnInitialized()
    {
        _caOptions = CAOptionsService.Options;
        CAOption = CAOptionsService.Default;
    }
}
~~~
