http://www.vbforums.com/showthread.php?845335-vb-net-Create-NEW-csv-file
Private Function ConvertToCSV(ByVal dt As DataTable) As String
    Dim sb As New Text.StringBuilder()

    For Each row As DataRow In dt.Rows
        sb.AppendLine(String.Join(",", (From i As Object In row.ItemArray Select i.ToString().Replace("""", """""").Replace(",", "\,").Replace(Environment.NewLine, "\" & Environment.NewLine).Replace("\", "\\")).ToArray()))
    Next

    Return sb.ToString()
End Function

IO.File.WriteAllText("myfile.csv", ConvertToCSV(MyDataTable))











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
            sb.AppendLine(String.Join(",", (From i As Object In row.ItemArray Select i.ToString().Replace("""", """""").Replace(",", "\,").Replace(Environment.NewLine, "\" & Environment.NewLine).Replace("\", "\\")).ToArray()))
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
        table.Rows.Add(25, "Indocin
sdgfsdgsd", "David", DateTime.Now)
        table.Rows.Add(50, "Enebrel
sdfsdfs", "Sam
sdfsdf", DateTime.Now)
        table.Rows.Add(10, "Hydralazine", "Christoff", DateTime.Now)
        table.Rows.Add(21, "Combivent", "Janet
sdfsdfsd", DateTime.Now)
        table.Rows.Add(100, "Dilantin 
fsdfsdfgdfsgdf", "Melanie", DateTime.Now)
        Return table
    End Function
End Module
