using System;
using System.Collections.Generic;
using System.Linq;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Input;
using System.Windows.Media;


namespace DrawToolsLib
{
    public class GraphicsPolygon : GraphicsRectangleBase
    {

        #region Class Members        
        private Point[] points;
        StreamGeometry steamGeometry;
        BoundingBoxOfPoints boundingBox = new BoundingBoxOfPoints();
        double limitedWH = 0.5;// limit width, height
        #endregion Class Members

        #region Constructors

        public GraphicsPolygon(Point[] pointList, double lineWidth, Color objectColor, double actualScale, DashStyle lineStyle, double angle)
        {
            this.points = pointList;
            GetToDrawRectange(pointList);

            this.rectangleLeft = pointList[boundingBox.IndexOfLeftCoordinate].X;
            this.rectangleTop = pointList[boundingBox.IndexOfTopCoordinate].Y;
            this.rectangleRight = pointList[boundingBox.IndexOfRightCoordinate].X;
            this.rectangleBottom = pointList[boundingBox.IndexOfBottomCoordinate].Y;

            this.graphicsLineWidth = lineWidth;
            this.graphicsLineStyle = lineStyle;
            this.graphicsAngle = angle;
            this.graphicsObjectColor = objectColor;
            this.graphicsActualScale = actualScale;
        }
        /// <summary>
        /// Test whether object contains point
        /// </summary>
        public override bool Contains(Point point)
        {
            if (IsSelected)
            {
                return this.Rectangle.Contains(point);
            }
            else
            {
                return steamGeometry.FillContains(point) || steamGeometry.StrokeContains(new Pen(Brushes.Black, ActualLineWidth), point);
            }
        }
        /// <summary>
        /// Test whether object intersects with rectangle
        /// </summary>
        public override bool IntersectsWith(Rect rectangle)
        {
            RectangleGeometry rg = new RectangleGeometry(rectangle);    // parameter
            StreamGeometry eg = new StreamGeometry();        // this object rectangle

            PathGeometry p = Geometry.Combine(rg, steamGeometry, GeometryCombineMode.Intersect, null);

            return (!p.IsEmpty());
        }

        /// <summary>
        /// Serialization support
        /// </summary>
        public override PropertiesGraphicsBase CreateSerializedObject()
        {
            return new PropertiesGraphicsPolygon(this);
        }
        #endregion

        /// <summary>
        /// Draw object
        /// </summary>
        public override void Draw(DrawingContext drawingContext)
        {
            if (drawingContext == null)
            {
                throw new ArgumentNullException("drawingContext");
            }
            Pen pen = new Pen(new SolidColorBrush(ObjectColor), ActualLineWidth);
            pen.DashStyle = graphicsLineStyle;

            RotateTransform rotateTransform1 = new RotateTransform(graphicsAngle, Rectangle.Left + (Rectangle.Width / 2), Rectangle.Top + (Rectangle.Height / 2));
            drawingContext.PushTransform(rotateTransform1);
            ////Geometry  
            //// Open the context to use for drawing.          
            MakeGeometryFromPoints(ref points);
            // Draw.
            drawingContext.DrawGeometry(null, pen, steamGeometry);

            base.Draw(drawingContext);
        }

        /// <summary>
        /// Return array of points.
        /// </summary>
        public Point[] GetPoints()
        {
            return points;
        }

        /// <summary>
        /// GetToDrawRectange: Get 4 point coordinate of Rectangle which bound a polygon
        /// bounding box of polygon
        /// </summary>
        /// <param name="pointList"></param>
        private void GetToDrawRectange(Point[] pointList)
        {
            double minx = pointList[0].X;
            double maxx = minx;
            double miny = pointList[0].Y;
            double maxy = miny;
            int minxi = 0;
            int maxxi = 0;
            int minyi = 0;
            int maxyi = 0;
            int numOfPoint = pointList.Length;
            for (int i = 1; i < numOfPoint; i++)
            {
                if (minx > pointList[i].X)
                {
                    minx = pointList[i].X;
                    minxi = i;
                }
                if (maxx < pointList[i].X)
                {
                    maxx = pointList[i].X;
                    maxxi = i;
                }
                if (miny > pointList[i].Y)
                {
                    miny = pointList[i].Y;
                    minyi = i;
                }
                if (maxy < pointList[i].Y)
                {
                    maxy = pointList[i].Y;
                    maxyi = i;
                }
            }

            boundingBox.IndexOfLeftCoordinate = minxi; //Left
            boundingBox.IndexOfTopCoordinate = minyi;//top
            boundingBox.IndexOfRightCoordinate = maxxi;//right
            boundingBox.IndexOfBottomCoordinate = maxyi;//bottom
        }

        /// <summary>
        /// Move object: translate polygon
        /// </summary>
        public override void Move(double deltaX, double deltaY)
        {
            rectangleLeft += deltaX;
            rectangleRight += deltaX;

            rectangleTop += deltaY;
            rectangleBottom += deltaY;

            // Find difference between previous and current position
            for (int i = 0; i < points.Length; i++)
            {
                points[i].X += deltaX;
                points[i].Y += deltaY;
            }
            MakeGeometryFromPoints(ref points);

            RefreshDrawing();
        }

        /// <summary>
        /// Move handle to new point(resizing polygon)
        /// </summary>        
        public override void MoveHandleTo(Point point, int handleNumber)
        {
            var tmpRect = Rectangle;
            double scaleX = 0.0;
            double scaleY = 0.0;
            switch (handleNumber)
            {
                case 1://fixRight, fixBottom
                    if (point.X >= Rectangle.Right - limitedWH) return;
                    if (point.Y >= Rectangle.Bottom - limitedWH) return;

                    rectangleLeft = point.X;
                    rectangleTop = point.Y;                    
                    scaleX = GetScaleFactor(point, tmpRect.Right, tmpRect, true);
                    scaleY = GetScaleFactor(point, tmpRect.Bottom, tmpRect, false);
                    for (int i = 0; i < points.Length; i++)
                    {
                        if (i != boundingBox.IndexOfRightCoordinate)//index right point
                        {
                            QuadraticResult result = Quadratic(scaleX, tmpRect.Right, points[i], true);
                            points[i].X = result.Value2;
                        }
                        if (i != boundingBox.IndexOfBottomCoordinate)//index bottom point
                        {
                            QuadraticResult result = Quadratic(scaleY, tmpRect.Bottom, points[i], false);
                            points[i].Y = result.Value2;
                        }
                    }
                    break;
                case 2://bottom fix
                    if (point.Y >= Rectangle.Bottom - limitedWH) return;

                    rectangleTop = point.Y;
                    scaleY = GetScaleFactor(point, tmpRect.Bottom, tmpRect, false);
                    for (int i = 0; i < points.Length; i++)
                    {
                        if (i != boundingBox.IndexOfBottomCoordinate)//index bottom point
                        {                           
                            QuadraticResult result = Quadratic(scaleY, tmpRect.Bottom, points[i], false);
                            points[i].Y = result.Value2;
                        }
                    }
                    break;
                case 3://fixLeft, fixBottom
                    if (point.X <= Rectangle.Left + limitedWH) return;
                    if (point.Y >= Rectangle.Bottom - limitedWH) return;

                    rectangleRight = point.X;
                    rectangleTop = point.Y;
                    scaleX = GetScaleFactor(point, tmpRect.Left, tmpRect, true);
                    scaleY = GetScaleFactor(point, tmpRect.Bottom, tmpRect, false);
                    for (int i = 0; i < points.Length; i++)
                    {
                        if (i != boundingBox.IndexOfLeftCoordinate)////index left point
                        {
                            QuadraticResult result = Quadratic(scaleX, tmpRect.Left, points[i], true);
                            points[i].X = result.Value1;
                        }
                        if (i != boundingBox.IndexOfBottomCoordinate)//index bottom point
                        {
                            QuadraticResult result = Quadratic(scaleY, tmpRect.Bottom, points[i], false);
                            points[i].Y = result.Value2;
                        }
                    }
                    break;
                case 4://fix left
                    if (point.X <= Rectangle.Left + limitedWH) return;

                    rectangleRight = point.X;
                    scaleX = GetScaleFactor(point, tmpRect.Left, tmpRect, true);
                    for (int i = 0; i < points.Length; i++)
                    {
                        if (i != boundingBox.IndexOfLeftCoordinate)////index left point
                        {
                            QuadraticResult result = Quadratic(scaleX, tmpRect.Left, points[i], true);
                            points[i].X = result.Value1;
                        }
                    }
                    break;
                case 5://fixLeft, fixTop
                    if (point.X <= Rectangle.Left + limitedWH) return;
                    if (point.Y <= Rectangle.Top + limitedWH) return;

                    rectangleRight = point.X;
                    rectangleBottom = point.Y;                    
                    scaleX = GetScaleFactor(point, tmpRect.Left, tmpRect, true);
                    scaleY = GetScaleFactor(point, tmpRect.Top, tmpRect, false);
                    for (int i = 0; i < points.Length; i++)
                    {
                        if (i != boundingBox.IndexOfLeftCoordinate)//index left point
                        {
                            QuadraticResult result = Quadratic(scaleX, tmpRect.Left, points[i], true);
                            points[i].X = result.Value1;
                        }
                        if (i != boundingBox.IndexOfTopCoordinate)//index top point
                        {
                            QuadraticResult result = Quadratic(scaleY, tmpRect.Top, points[i], false);
                            points[i].Y = result.Value1;
                        }
                    }
                    break;
                case 6://fix top
                    if (point.Y <= Rectangle.Top + limitedWH) return;

                    rectangleBottom = point.Y;
                    scaleY = GetScaleFactor(point, tmpRect.Top, tmpRect, false);
                    for (int i = 0; i < points.Length; i++)
                    {
                        if (i != boundingBox.IndexOfTopCoordinate)//index top point
                        {
                            QuadraticResult result = Quadratic(scaleY, tmpRect.Top, points[i], false);
                            points[i].Y = result.Value1;
                        }
                    }
                    break;
                case 7://fixRight, fixTop
                    if (point.X >= Rectangle.Right - limitedWH) return;
                    if (point.Y <= Rectangle.Top + limitedWH) return;

                    rectangleLeft = point.X;
                    rectangleBottom = point.Y;                    
                    scaleX = GetScaleFactor(point, tmpRect.Right, tmpRect, true);
                    scaleY = GetScaleFactor(point, tmpRect.Top, tmpRect, false);
                    for (int i = 0; i < points.Length; i++)
                    {
                        if (i != boundingBox.IndexOfRightCoordinate)//index right point
                        {
                            QuadraticResult result = Quadratic(scaleX, tmpRect.Right, points[i], true);
                            points[i].X = result.Value2;
                        }
                        if (i != boundingBox.IndexOfTopCoordinate)//index top point
                        {
                            QuadraticResult result = Quadratic(scaleY, tmpRect.Top, points[i], false);
                            points[i].Y = result.Value1;
                        }
                    }
                    break;
                case 8://fix right            
                    if (point.X >= Rectangle.Right - limitedWH) return;

                    rectangleLeft = point.X;
                    scaleX = GetScaleFactor(point, tmpRect.Right, tmpRect, true);                    
                    for (int i = 0; i < points.Length; i++)
                    {
                        if (i != boundingBox.IndexOfRightCoordinate)//index right point
                        {                               
                            QuadraticResult result = Quadratic(scaleX, tmpRect.Right, points[i], true);
                            points[i].X = result.Value2;
                        }
                    }
                    break;
            }
            MakeGeometryFromPoints(ref points);
            RefreshDrawing();
        }
        
        /// <summary>
        /// GetScaleFactor
        /// AB' = scale*AB
        /// AB = distance A coordinate and B coordinate
        /// AB' = distance A coordinate and B' coordinate
        /// using Rectangle: bounding box
        /// </summary>
        /// <param name="point"></param>
        /// <param name="fixValCoordinate"></param>
        /// <param name="oldRect"></param>
        /// <param name="isXCoordinate"></param>
        /// <returns></returns>
        private double GetScaleFactor(Point point, double fixValCoordinate, Rect oldRect, bool isXCoordinate)
        {
            if(isXCoordinate)
                return Math.Sqrt(Math.Pow((point.X - fixValCoordinate), 2) / Math.Pow((oldRect.Left - oldRect.Right), 2));
            else
                return Math.Sqrt(Math.Pow((point.Y - fixValCoordinate), 2) / Math.Pow((oldRect.Top - oldRect.Bottom), 2));
        }

        /// <summary>
        /// Quadratic a*Pow(x,2) + bx + c = 0
        /// </summary>
        /// <param name="a"></param>
        /// <param name="b"></param>
        /// <param name="c"></param>
        /// <returns></returns>
        private QuadraticResult Quadratic(double a, double b, double c)
        {
            var preRoot = b * b - 4 * a * c;
            if (preRoot < 0)
            {
                return new QuadraticResult(double.NaN, double.NaN);
            }
            else
            {                
                return new QuadraticResult((1.0 * Math.Sqrt(preRoot) - b) / (2.0 * a), (-1.0 * Math.Sqrt(preRoot) - b) / (2.0 * a));
            }
        }
        /// <summary>
        /// B move to B'
        /// Quadratic find coordinate of B'
        /// using Rectangle: bounding box
        /// </summary>
        /// <param name="scale"></param>
        /// <param name="fixValOfRectangle"></param>
        /// <param name="point"></param>
        /// <param name="isXCoordinate"></param>
        /// <returns></returns>
        private QuadraticResult Quadratic(double scale, double fixValOfRectangle, Point point, bool isXCoordinate)
        {
            double a = 1.0;
            double b = -2 * fixValOfRectangle;
            double c = 0.0;

            if (isXCoordinate)
                c = Math.Pow(fixValOfRectangle, 2) - Math.Pow(scale, 2) * Math.Pow((point.X - fixValOfRectangle), 2);
            else
                c = Math.Pow(fixValOfRectangle, 2) - Math.Pow(scale, 2) * Math.Pow((point.Y - fixValOfRectangle), 2);

            return Quadratic(a, b, c);            
        }
        /// <summary>
        /// MakeGeometryFromPoints: Create StreamGeometry from point list
        /// </summary>
        /// <param name="points"></param>
        void MakeGeometryFromPoints(ref Point[] points)
        {
            //Geometry
            steamGeometry = new StreamGeometry();
            steamGeometry.FillRule = FillRule.EvenOdd;

            // Open the context to use for drawing.
            using (StreamGeometryContext context = steamGeometry.Open())
            {
                // Start at the first point.
                context.BeginFigure(points[0], true, true);

                // Add the points after the first one.
                context.PolyLineTo(points.Skip(1).ToArray(), true, false);
            }
        }

        public class QuadraticResult
        {
            public double Value1 { get; set; }
            public double Value2 { get; set; }
            public QuadraticResult(double val1, double val2)
            {
                Value1 = val1;
                Value2 = val2;
            }
        }

        public class BoundingBoxOfPoints
        {
            public int IndexOfLeftCoordinate { get; set; }
            public int IndexOfTopCoordinate { get; set; }
            public int IndexOfRightCoordinate { get; set; }
            public int IndexOfBottomCoordinate { get; set; }        
        }
    }
}
