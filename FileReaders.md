# FileReader class library

1. vytvoriť knižnicu tried FileReaders
2. Interface IFileReader
    - funkcia List<string> ReadFile(string filename), 
3. Class TxtFileReader
    - implementuje IFileReader
    - precita riadky v txt subore
      - použi File.ReadAllLines(file)
4. Class JsonFileReader
    - implementuje IfileReader
    - deserializuje json subor v ktorom je array stringov
      - použi File.ReadAllText(file) a potom JsonSerializer.Deserialize(text)
5. FileReaderAdapter
    - ma dictionary IFileReaderov "readers"
       - private readonly Dictionary<string, IFileReader> readers
       - v konstruktore nastav na prazdny dictionary
    - metoda void RegisterReader(string koncovka, IFileReader reader)
       - zaregistruje IFileReader do dictionary pod koncovkou
          - použi readers.Add(extension, reader)
    - funkcia List<string> ReadFile(string file)
       - vracia list stringov
       - podla koncovky najde spravny reader v dictionary a použije ho na precitanie suboru
         - var koncovka = Path.GetExtension(file)
         - var reader = readers.GetValueOrDefault(koncovka)
         - potom reader.ReadFile(file)
6. V Program potom vytovor fileReaderAdapter, 
   - zaregistruj jeden TextFileReader a jeden JsonFileReader pod klucmi "txt" a "json"
   - pouzi fileReaderAdapter na precitanie obsahu jedneho txt a jedneho json suboru
   