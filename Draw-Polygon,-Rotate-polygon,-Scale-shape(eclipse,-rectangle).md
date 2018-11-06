https://stackoverflow.com/questions/8118745/how-can-i-resize-a-rotated-rectangle-with-aspect-ratio
https://stackoverflow.com/questions/47879845/how-to-set-center-point-of-rectangle-after-rotate-and-resize-keep-old-location
https://en.wikipedia.org/wiki/Cartesian_coordinate_system#Distance_between_two_points
https://www.codeproject.com/Tips/1223125/Resize-and-Rotate-Shapes-in-GDIplus
https://social.msdn.microsoft.com/Forums/vstudio/en-US/996df497-41d1-42d9-a665-05aa9f35b577/resize-drawingvisual-after-rotation?forum=wpf

//***) scale shapes(rectangle, polygon, eclipse)

1. From old point and new point => define scale: AB' = scale * AB
2. define another coordinate of rectangle base on scale: 
3. => points[] from 2
4. Create geomytry from 3
5. Redraw


//***) Rotate polygon around center point
Main)
	https://math.stackexchange.com/questions/1917449/rotate-polygon-around-center-and-get-the-coordinates
	https://math.stackexchange.com/questions/270194/how-to-find-the-vertices-angle-after-rotation
	https://stackoverflow.com/questions/13767301/how-to-rotate-a-polygon-points-around-a-point-in-java
Step1. Reorganize your data a bit. Let us store the coordinates (xj,yj) of the vertices of the polygon your points in a 2×n array called P, like this
	P=[x1y1x2y2x3y3……xnyn]
Step2. Compute the centroid (a,b) that you need. If you are looking for the centroid of the vertices of the polygon you can do it as follows
	[ab]=1n([x1y1]+[x2y2]+[x3y3]+...+[xnyn])
	Note that there are various notions of centroid, depending on how you view your polygon -- a finite set of mass-points, a frame (a set of points and struts) or as a whole object with equally distributed mass inside the polygon. You can check the formulas on the net.

Step 3. Fill up another 2×n array
	C=[ababab……ab]
Step 4. Define the 2×2 rotation matrix of angle θ (the angle of rotation you choose)

	R=[cosθsinθ−sinθcosθ]
Step 5. The rotated polygon around the centroid (a,b) with rotation angle θ as follows

	Pnew=R⋅(P−C)+C
	where ⋅ is matrix multiplication and − and + are matrix subtraction and addition (basically component-wise).

	Pnew contains the vertices of the rotated polygon.
	
	
	TCP/IP
	
	
//I) Draw polygon
1. For DrawingContext, there is no Draw Polygon functionality. DrawingContext.DrawGeometry is the generic version to drawing arbitrary shapes

2. For example

   For the above polygon (triangle (1, 50) > (10, 80) > (50, 50)), you have to create the geometry equivalent
		Point point2 = new Point(10, 80);
		Point point3 = new Point(50, 50);
		StreamGeometry streamGeometry = new StreamGeometry();
		using (StreamGeometryContext geometryContext = streamGeometry.Open())
		{
			geometryContext.BeginFigure(new Point(1, 50), true, true);
			PointCollection points = new PointCollection
										 {
											 point2,
											 point3
										 };
			geometryContext.PolyLineTo(points, true, true);
		}

		// Draw the polygon visual
		DrawingVisual visual = new DrawingVisual();
		using (DrawingContext context = visual.RenderOpen())
		{
			context.DrawGeometry(Brushes.LightGreen, new Pen(Brushes.White, 2), streamGeometry);
		}
//II) Rotate

	Step1. Define coordinate of center point of current polygon
	Setp2. Define rotation coordinate by angle for each coordinate in polygon
			https://math.stackexchange.com/questions/270194/how-to-find-the-vertices-angle-after-rotation
			https://math.stackexchange.com/questions/1917449/rotate-polygon-around-center-and-get-the-coordinates
			centerPoint(p,q)
			θ: angle
			x' = (x−p)cos(θ)−(y−q)sin(θ)+p
			y' = (x−p)sin(θ)+(y−q)cos(θ)+q
	Step3. Draw polygon
			http://csharphelper.com/blog/2015/04/render-polygons-and-polylines-in-a-wpf-program-using-c/
	Step4. select polygon: Contains and Intersect function
 
	// Draw a polygon or polyline.
	private static void DrawPolygonOrPolyline(
		this DrawingContext drawingContext,
		Brush brush, Pen pen, Point[] points, FillRule fill_rule,
		bool draw_polygon)
	{
		// Make a StreamGeometry to hold the drawing objects.
		StreamGeometry geo = new StreamGeometry();
		geo.FillRule = fill_rule;

		// Open the context to use for drawing.
		using (StreamGeometryContext context = geo.Open())
		{
			// Start at the first point.
			context.BeginFigure(points[0], true, draw_polygon);
			
			// Add the points after the first one.
			context.PolyLineTo(points.Skip(1).ToArray(), true, false);
		}

		// Draw.
		drawingContext.DrawGeometry(brush, pen, geo);
	}
	
	
	// Draw a polygon.
	public static void DrawPolygon(this DrawingContext drawingContext,
		Brush brush, Pen pen, Point[] points, FillRule fill_rule)
	{
		drawingContext.DrawPolygonOrPolyline(
			brush, pen, points, fill_rule, true);
	}

	// Draw a polyline.
	public static void DrawPolyline(this DrawingContext drawingContext,
		Brush brush, Pen pen, Point[] points, FillRule fill_rule)
	{
		drawingContext.DrawPolygonOrPolyline(
			brush, pen, points, fill_rule, false);
	}	
	