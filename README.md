Using Hi there 👋;

namespace GitHubProfile
{
    public record DeveloperProfile
    {
        public string Name { get; init; } = "Rafael Coelho";
        public string Role { get; init; } = "Junior .NET Developer (1 Year Exp)";
        public string[] CurrentStack { get; init; } = { "VB.NET", "Windows Forms", "SQL Server" };
        public string[] LearningPath { get; init; } = { "C#", "ASP.NET Core", "Full Stack Web" };
        public string CareerGoal { get; init; } = "Become a Full Stack Developer 🚀";
        public void DisplayStatus()
        {
            Console.WriteLine($"👋 Hi, I'm {Name}, a {Role}.");
            Console.WriteLine($"⚡ Currently maintaining: {string.Join(", ", CurrentStack)}");
            Console.WriteLine($"🔥 Actively mastering: {string.Join(", ", LearningPath)} ➔ {CareerGoal}");
        }
    }
}
