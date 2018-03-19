## LinqPad Query To Explore Api ##

```
<Query Kind="Program">
  <NuGetReference>FFRKApi.Dto</NuGetReference>
  <NuGetReference>Newtonsoft.Json</NuGetReference>
  <NuGetReference>System.Net.Http</NuGetReference>
  <Namespace>FFRKApi.Dto.Api</Namespace>
  <Namespace>Newtonsoft.Json</Namespace>
  <Namespace>System.Net.Http</Namespace>
  <Namespace>System.Net.Http.Headers</Namespace>
  <Namespace>System.Threading.Tasks</Namespace>
</Query>

async Task Main()
{
	string baseUri = "http://ffrkapi.azurewebsites.net/api/v1.0/";	
	string query = "SoulBreaks/Effect/attach%20ice"; //sample query; replace with your own
	
	HttpClient client = GetHttpClient(baseUri);
	//return type of result is for this sample query; replace with your own
	IList<SoulBreak> result = await ExecuteHttpGet<IList<SoulBreak>>(client, query); 
	
	//perform any manipulations or Linq queries on the return obejcts here
	
	result.Dump("Result");
}

HttpClient GetHttpClient(string baseUri)
{
	HttpClient client = new HttpClient();

	client.BaseAddress = new Uri(baseUri);
	client.DefaultRequestHeaders.Accept.Clear();
	client.DefaultRequestHeaders.Accept.Add(new MediaTypeWithQualityHeaderValue("application/json"));//ACCEPT header
	client.Timeout = TimeSpan.FromMilliseconds(1000000);
	
	return client;
}

async Task<T> ExecuteHttpGet<T>(HttpClient client, string query)
{
	var response = await client.GetAsync(query);
	T result = default(T);

	if (response.IsSuccessStatusCode)
	{
		string payload = await response.Content.ReadAsStringAsync();
		result = JsonConvert.DeserializeObject<T>(payload);
	}
	else
	{
		string errorText = await response.Content.ReadAsStringAsync();
		errorText.Dump("Error");
	}
	
	return result;
}

```