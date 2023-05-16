Welcome to the Gists wiki!
```csharp 
using System;
using System.Net;
using System.Net.Http;
using System.Threading.Tasks;
using Microsoft.IdentityModel.Protocols;
using Microsoft.IdentityModel.Protocols.OpenIdConnect;
using Microsoft.IdentityModel.Tokens;

namespace MyNamespace
{
    public class Program
    {
        private static readonly string teamDomain = "https://test.cloudflareaccess.com";
        private static readonly string certsURL = $"{teamDomain}/cdn-cgi/access/certs";
        private static readonly string policyAUD = "4714c1358e65fe4b408ad6d432a5f878f08194bdb4752441fd56faefa9b2b6f2";

        private static async Task<OpenIdConnectConfiguration> GetConfigurationAsync()
        {
            IConfigurationManager<OpenIdConnectConfiguration> configurationManager =
                new ConfigurationManager<OpenIdConnectConfiguration>(certsURL, new OpenIdConnectConfigurationRetriever());

            return await configurationManager.GetConfigurationAsync();
        }

        private static TokenValidationParameters CreateTokenValidationParameters()
        {
            return new TokenValidationParameters
            {
                ValidAudience = policyAUD,
                ValidateIssuer = false, // Set to true if issuer validation is required
                IssuerSigningKeys = GetSigningKeys()
            };
        }

        private static SecurityKey[] GetSigningKeys()
        {
            // Retrieve the signing keys from the OIDC configuration
            var configuration = GetConfigurationAsync().GetAwaiter().GetResult();
            return configuration.SigningKeys;
        }

        public static void Main(string[] args)
        {
            using (var httpClient = new HttpClient())
            {
                httpClient.BaseAddress = new Uri(teamDomain);
                var tokenValidationParameters = CreateTokenValidationParameters();

                var server = new HttpListener();
                server.Prefixes.Add("http://localhost:3000/");
                server.Start();

                while (true)
                {
                    var context = server.GetContext();
                    var request = context.Request;
                    var response = context.Response;

                    if (request.Headers["Cf-Access-Jwt-Assertion"] == null)
                    {
                        response.StatusCode = (int)HttpStatusCode.Unauthorized;
                        response.Close();
                        continue;
                    }

                    var accessToken = request.Headers["Cf-Access-Jwt-Assertion"];

                    var tokenHandler = new JwtSecurityTokenHandler();
                    try
                    {
                        tokenHandler.ValidateToken(accessToken, tokenValidationParameters, out _);
                    }
                    catch
                    {
                        response.StatusCode = (int)HttpStatusCode.Unauthorized;
                        response.Close();
                        continue;
                    }

                    var welcomeMessage = "welcome";
                    var buffer = System.Text.Encoding.UTF8.GetBytes(welcomeMessage);
                    response.ContentLength64 = buffer.Length;
                    var output = response.OutputStream;
                    output.Write(buffer, 0, buffer.Length);
                    output.Close();
                }
            }
        }
    }
}

```