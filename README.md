## Meysam Hosseini
.NET Software Engineer

```csharp
namespace GitHub.ReadMe;
public class Program
{
    static void Main() => DisplayProfile();
    private static void DisplayProfile()
    {
        var sections = new Dictionary<string, string>
        {
            {
                "Introduction",
                "I'm a software developer, interested in " +
                "building practical software and continuously " +
                "improving my engineering skills."
            },
            {
                "Technologies",
                "C# · .NET · JavaScript · SQL Server"
            }
        };
        foreach (var section in sections)
        {
            Console.WriteLine(
                section.Key +
                Environment.NewLine +
                section.Value +
                Environment.NewLine);
        }
    }
}
```

### Links
[![Website](https://img.shields.io/badge/Website-gray)](https://www.meysam-hosseini.ir)
[![Email](https://img.shields.io/badge/Email-purple)](mailto:hosdvo@yahoo.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-blue)](https://linkedin.com/in/hosdvo)
[![GitHub](https://img.shields.io/badge/GitHub-red)](https://www.github.com/hosdvo)
