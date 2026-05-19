👋 Hi there, I'm a .NET Developer!

Welcome to my GitHub profile. I'm a developer passionate about building efficient applications and constantly learning new technologies.

💻 My Profile

Below is a C# representation of my current tech stack and career focus.

using System;

namespace GitHubProfile
{
    
    public record DeveloperProfile
    {
        public string Name { get; init; } = "Rafael Coelho";
        public string Role { get; init; } = "Junior .NET Developer (1 Year Exp)";
        public string[] CurrentStack { get; init; } = { "VB.NET", "Windows Forms", "SQL Server" };
        public string[] LearningPath { get; init; } = { "C#", "ASP.NET Core", "Full Stack Web" };
        public string CareerGoal { get; init; } = "Become a Modern Full Stack Developer 🚀";

        public void DisplayStatus()
        {
            Console.WriteLine($"👋 Hi, I'm {Name}, a {Role}.");
            Console.WriteLine($"⚡ Currently maintaining: {string.Join(", ", CurrentStack)}");
            Console.WriteLine($"🔥 Actively mastering: {string.Join(", ", LearningPath)} ➔ {CareerGoal}");
        }
    }
}


🛠️ Core Technologies & Learning Path

Current focus at work: Maintaining robust desktop systems using VB.NET, Windows Forms, and SQL Server.

Active learning: Deep diving into the modern C# ecosystem, building web APIs with ASP.NET Core, and preparing for full-stack web architectures.
