<p alingn="center">
  <img src="tablero.webp" width="100%" height="300px" alt="Portada">
  
  
  
  
  
  
</p>
## Construyendo proyectos de desarrollo y  programacion desde 0👋
// =============================================================
// AUTOPILOT SYSTEM // FLIGHT ID: AF-Ariel-DAW
// =============================================================
// Status: <span style="color: #facc15;">ENGAGED</span> | Target Alt: 35000 ft | Next Wpt: LIML
// =============================================================

public class AutopilotControl
{
    const string PilotName = "Ariel Herrera";
    const int MaxCruiseAltitude = 35000;
    public int CurrentAltitude { get; set; } = 1200;
    public int CurrentSpeedKts { get; set; } = 210;
    public bool IsAutopilotActive { get; set; } = true;
    public string CurrentPhase { get; set; } = "CLIMB";

    public void UpdateFlightStatus()
    {
        if (IsAutopilotActive && CurrentAltitude < MaxCruiseAltitude)
        {
            Console.WriteLine($"SYSTEM: Increasing Alt to {MaxCruiseAltitude} ft.");
            // Lógica de ascenso simulada...
        }
        else if (CurrentAltitude >= MaxCruiseAltitude)
        {
            Console.WriteLine($"STATUS: <span style="color: #4ade80;">CRUISE ACHIEVED</span>. Holding {MaxCruiseAltitude} ft.");
            CurrentPhase = "CRUISE";
        }
    }
}
// ✈️ Destino: Full Stack Web Dev @ DAW studies.
<!--
**Ariel-Enrique-Herrera-Sanchez/Ariel-Enrique-Herrera-Sanchez** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
<img src="img.gif" width="100%" alt="Portada">
