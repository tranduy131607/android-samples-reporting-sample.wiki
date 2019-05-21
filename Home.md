http://www.vbforums.com/showthread.php?845335-vb-net-Create-NEW-csv-file
https://social.msdn.microsoft.com/Forums/vstudio/en-US/40dd5e98-a273-43b1-bcfd-666cca2dd295/how-to-write-data-into-second-line-of-the-same-cell-in-csv-file-using-c-code?forum=csharpgeneral

Imports System.Text

Module Module1

    Sub Main()
        Dim dt As DataTable = New DataTable()
        dt.Columns.Add()
        IO.File.WriteAllText("D:\myfile.csv", ConvertToCSV(GetTable()))


        Dim filePath As String = "d:\test.csv"
        Dim delim As String = ","
        Dim outString As StringBuilder = New StringBuilder()
        outString.Append("""")
        outString.Append("Line 1, can have commas" & vbLf)
        outString.Append("Line 2" & vbLf)
        outString.Append("Line 3")
        outString.Append("""")
        outString.Append(delim)
        IO.File.WriteAllText(filePath, outString.ToString())



        Dim a As Integer = 0
    End Sub
    Private Function ConvertToCSV(ByVal dt As DataTable) As String
        Dim sb As New Text.StringBuilder()

        For Each row As DataRow In dt.Rows
            sb.AppendLine(String.Join(",", (From i As Object In row.ItemArray Select i.ToString().Replace("\", "\\")).ToArray()))
        Next

        Return sb.ToString()
    End Function

    Function GetTable() As DataTable
        ' Create new DataTable instance.
        Dim table As New DataTable

        ' Create four typed columns in the DataTable.
        table.Columns.Add("Dosage", GetType(Integer))
        table.Columns.Add("Drug", GetType(String))
        table.Columns.Add("Patient", GetType(String))
        table.Columns.Add("Date", GetType(DateTime))

        ' Add five rows with those columns filled in the DataTable.
        table.Rows.Add(25, """jkkllkjk
sdfsdfsd
sdfsdfsd""", "David", DateTime.Now)
        table.Rows.Add(50, """Enebrel 
Line 1 
sdfsdf""", DateTime.Now)
        table.Rows.Add(10, """Hydralazine 
dfsffds
sdfsdfsd""", "Christoff", DateTime.Now)
        table.Rows.Add(21, """Combivent
dfsfsdf
sdfsdfsdf""", """sdfsdfsdf
sdfsdfsd
sdfsdfsd
dfsdfsdf""", DateTime.Now)
        table.Rows.Add(100, """Dilantin 
sdfsdf
dfssdfds""", "Melanie", DateTime.Now)
        Return table
    End Function
End Module
