using Lægeklinik.Codes;
using Lægeklinik.Interface;

namespace Lægeklinik
{
    internal class Program
    {
        static void Main(string[] args)
        {
            //Tilføjer Læger til listen
            Læge øjenlæge = new Læge("Peter", "Hansen", 11111111, "Øjenlæge");
            Læge radiologi = new Læge("Martin", "Jensen", 22222222, "Radiologi");
            Læge kirurgi = new Læge("Thomas", "Olsen", 33333333, "Kirurgi");
            Læge onkologi = new Læge("Ole", "Nielsen", 44444444, "Onkologi");
            Læge tandlæge = new Læge("Peter", "Parker", 55555555, "TandLæge");

            // Patienter
            //Patient 1
            Console.Write("Patient Fornavn: ");
            string? fornavn = Console.ReadLine();

            Console.Write("Patient Efternavn: ");
            string? efternavn = Console.ReadLine();

            Console.Write("Patien Tlf.nr.: ");
            string? tlfnrInput = Console.ReadLine();
            if (!int.TryParse(tlfnrInput, out int tlfnr))
            {
                Console.WriteLine("Ugyldigt Telefonummer.");
                return;
            }

            Console.WriteLine("\nLæger: øjenlæge, radiologi, kirurgi, onkologi, tandlæge");
            Console.Write("Tildelt læge: ");
            string? tildeltlæge = Console.ReadLine();

            Læge valgtLæge;
            switch (tildeltlæge.ToLower())
            {
                case "øjenlæge":
                    valgtLæge = øjenlæge;
                    Console.ForegroundColor = ConsoleColor.Green;
                    Console.WriteLine("\nPatient Registreret!\n");
                    Console.ResetColor();
                    break;
                case "radiologi":
                    valgtLæge = radiologi;
                    Console.ForegroundColor = ConsoleColor.Green;
                    Console.WriteLine("\nPatient Registreret!\n");
                    Console.ResetColor();
                    break;
                case "kirurgi":
                    valgtLæge = kirurgi;
                    Console.ForegroundColor = ConsoleColor.Green;
                    Console.WriteLine("\nPatient Registreret!\n");
                    Console.ResetColor();
                    break;
                case "onkologi":
                    valgtLæge = onkologi;
                    Console.ForegroundColor = ConsoleColor.Green;
                    Console.WriteLine("\nPatient Registreret!\n");
                    Console.ResetColor();
                    break;
                case "tandlæge":
                    valgtLæge = tandlæge;
                    Console.ForegroundColor = ConsoleColor.Green;
                    Console.WriteLine("\nPatient Registreret!\n");
                    Console.ResetColor();
                    break;
                default:
                    Console.WriteLine("Ugyldigt lægenavn.");
                    return;
            }

            

            Patient patient = new Patient(fornavn, efternavn, tlfnr);
            patient.TildelLæge(øjenlæge);
            patient.TildelLæge(radiologi);
            patient.TildelLæge(valgtLæge);



            // DISPLAY
            Console.WriteLine($"Patient Fornavn: {patient.ForNavn} \nPatient Efternavn: {patient.EfterNavn} \nTlf: {patient.TlfNr}\n");

            Console.WriteLine("Patients tildelte læger:");
            foreach (Læge læge in patient.TildelteLæger)
            {
                Console.WriteLine($"{læge.ForNavn} {læge.EfterNavn}  - {læge.TlfNr} - {læge.Specialitet}");
            }
        }
    }
}
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace Lægeklinik.Interface
{
    internal interface IPerson
    {
        public string ForNavn { get; }
        public string EfterNavn { get; }
        public int TlfNr { get; }

    }
}
using Lægeklinik.Interface;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace Lægeklinik.Codes
{
    internal class Patient : Person
    {
        public List<Læge> TildelteLæger { get; } = new List<Læge>();

        public Patient(string fornavn, string efternavn, int tlfnr) : base(fornavn, efternavn, tlfnr)
        {
            TildelteLæger = new List<Læge>();
        }
        public void TildelLæge(Læge læge)
        {
            // Tjek for kombinationen af Kirurgi og Onkologi
            if (TildelteLæger.Exists(l => l.Specialitet == "Kirurgi" || l.Specialitet == "Onkologi") &&
                (læge.Specialitet == "Kirurgi" || læge.Specialitet == "Onkologi"))
            {
                throw new Exception("Advarsel: En patient kan ikke have Kirurgi og Onkologi samtidig.");
            }

            // Tjek antallet af patienter tildelt lægen
            if (TildelteLæger.Count >= 3)
            {
                throw new Exception("Advarsel: Lægen har allerede 3 eller flere patienter.");
            }

            TildelteLæger.Add(læge);
        }


    }
}
using Lægeklinik.Interface;

namespace Lægeklinik.Codes
{
    internal class Læge : Person, IPerson
    {
        public string Specialitet { get; }

        public Læge(string fornavn, string efternavn, int tlfnr, string specialitet) : base(fornavn, efternavn, tlfnr)
        {
            Specialitet = specialitet;
        }

    }
}
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace Lægeklinik.Codes
{
    abstract class Person
    {
        public string ForNavn { get; set; }
        public string EfterNavn { get; set; }
        public int TlfNr { get; set; }

        public Person(string fornavn, string efternavn, int tlfnr)
        {
            ForNavn = fornavn;
            EfterNavn = efternavn;
            TlfNr = tlfnr;
        }

    }
}