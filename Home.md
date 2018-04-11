Example code of using this class



    'EXAMPLES
    Dim toWrite As New List(Of CSVWriter)
    Dim t As Threading.Thread
    Dim fileName = "a.csv"
    Dim filePath = Path.GetTempPath & fileName
    Dim columns As String() = {"col1", "col2", "col3"}


    Sub Main()
        Dim p = Path.GetTempPath & fileName
        If File.Exists(filePath) Then
            File.Delete(filePath)
        End If
        addData()
        readData()
        updateData()
        Console.ReadLine()
    End Sub






    Private Sub addData()
        For i = 0 To 10
            Dim data As String() = {"1" & i.ToString, "c" & i.ToString, "fi" & i.ToString}
            Dim csvWriter = New CSVWriter(filePath, columns, data)
            csvWriter.appendData()
        Next
    End Sub

    Private Sub readData()
        Dim t As New CSVReader(filePath, columns)
        'read all lines
        t.readLinesFromTable()
        Console.WriteLine("All lines From table")
        t.printRows()
        Console.WriteLine()
        'read filtered lines
        Console.WriteLine("Filred lines From table")
        t.readLinesFromTable("col1", CSV.equal, "11")
        t.printRows()
        Console.WriteLine()
    End Sub

    Private Sub updateData()
        Dim t As New CSVReader(Path.GetTempPath & fileName, columns)
        t.readLinesFromTable()
        Console.WriteLine("BEFORE UPDATING")
        t.printRows()
        Console.WriteLine()
        Dim u As New CSVUpdater(t)
        u.updateRow("col1", "1", "col1", CSV.equal, "11")
        t.readLinesFromTable()
        Console.WriteLine("AFTER UPDATING")
        t.printRows()
        Console.WriteLine()
        'PRESISTING DATA BACK TO CSV FILE
        u.presistChanges()
        u.renameTempFile()
        Console.WriteLine("Data retreieved from csv file after presisting changes")
        readData()
    End Sub
