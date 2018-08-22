 Private Function GetErrorVideoDurationList2() As List(Of VideoDuration)
        Dim ErrorVideoDurationList As New List(Of VideoDuration)
        Dim tmpList As New List(Of VideoDuration)
        For Each item As LocalPlayerPlus In m_ListLocalPlayerPlus
            If item.VideoDurationList IsNot Nothing Then
                Dim errorList = item.VideoDurationList.Where(Function(x) x.IsHasData = False).ToList()
                If errorList IsNot Nothing Then
                    ErrorVideoDurationList.AddRange(errorList)
                End If
            End If
        Next
        If ErrorVideoDurationList.Count > 0 Then
            tmpList = Recursive(ErrorVideoDurationList)
        End If
        Return tmpList
    End Function
Private Function GetIntersectVideoDuration(dateRange1 As VideoDuration, dateRange2 As VideoDuration) As VideoDuration
        Dim _item As VideoDuration = New VideoDuration()

        If dateRange1.StartTime < dateRange2.StartTime AndAlso dateRange1.EndTime < dateRange2.StartTime OrElse dateRange1.StartTime > dateRange2.EndTime AndAlso dateRange1.EndTime > dateRange2.EndTime Then
            Return Nothing
        End If

        Dim _from As DateTime = If(dateRange1.StartTime < dateRange2.StartTime, dateRange2.StartTime, dateRange1.StartTime)
        Dim _to As DateTime = If(dateRange1.EndTime > dateRange2.EndTime, dateRange2.EndTime, dateRange1.EndTime)
        Dim result = New VideoDuration(_from, _to)
        Return result
    End Function

    Function Recursive(errorList As List(Of VideoDuration)) As List(Of VideoDuration)

        Dim tmpList As New List(Of VideoDuration)
        Dim hasIntersectData As Boolean = False
        For i = 0 To errorList.Count - 2
            For j = i + 1 To errorList.Count - 1
                Dim _item As VideoDuration = GetIntersectVideoDuration(errorList(i), errorList(j))
                If _item IsNot Nothing Then
                    tmpList.Add(_item)
                    hasIntersectData = True
                End If
            Next
        Next


        If hasIntersectData Then
            Return Recursive(tmpList)
        Else
            Return errorList
        End If

    End Function