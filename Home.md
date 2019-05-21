http://www.vbforums.com/showthread.php?845335-vb-net-Create-NEW-csv-file
Private Function ConvertToCSV(ByVal dt As DataTable) As String
    Dim sb As New Text.StringBuilder()

    For Each row As DataRow In dt.Rows
        sb.AppendLine(String.Join(",", (From i As Object In row.ItemArray Select i.ToString().Replace("""", """""").Replace(",", "\,").Replace(Environment.NewLine, "\" & Environment.NewLine).Replace("\", "\\")).ToArray()))
    Next

    Return sb.ToString()
End Function

IO.File.WriteAllText("myfile.csv", ConvertToCSV(MyDataTable))