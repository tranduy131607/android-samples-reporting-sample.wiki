using System;
using System.Linq;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Input;
using System.Windows.Media;



namespace DrawToolsLib
{
    /// <summary>
    ///  Rectangle graphics object.
    /// </summary>
    public class GraphicsRectangle : GraphicsRectangleBase
    {
        #region Constructors

        public GraphicsRectangle(double left, double top, double right, double bottom,
            double lineWidth, Color objectColor, double actualScale, DashStyle lineStyle, double angle)
        {
            this.rectangleLeft = left;
            this.rectangleTop = top;
            this.rectangleRight = right;
            this.rectangleBottom = bottom;
            this.graphicsLineWidth = lineWidth;
            this.graphicsLineStyle = lineStyle;
            this.graphicsAngle = angle;
            this.graphicsObjectColor = objectColor;
            this.graphicsActualScale = actualScale;

            //RefreshDrawng();
        }

        public GraphicsRectangle()
            :
            this(0.0, 0.0, 100.0, 100.0, 1.0, Colors.Black, 1.0, System.Windows.Media.DashStyles.Solid, 0.0)
        {
        }

        #endregion Constructors

        private Point[] points;
        public StreamGeometry steamGeometry;
        #region Overrides

        /// <summary>
        /// Draw object
        /// </summary>
        public override void Draw(DrawingContext drawingContext)
        {
            if (drawingContext == null)
            {
                throw new ArgumentNullException("drawingContext");
            }
            Point CenterPoint = new Point(Rectangle.Left + (Rectangle.Width / 2), Rectangle.Top + (Rectangle.Height / 2));
            RotateTransform rotateTransform1 = new RotateTransform(graphicsAngle, CenterPoint.X, CenterPoint.Y);
            drawingContext.PushTransform(rotateTransform1);
            Pen pen = new Pen(new SolidColorBrush(ObjectColor), ActualLineWidth);
            pen.DashStyle = graphicsLineStyle;

            drawingContext.DrawRectangle(
                null,
                pen,
                Rectangle);
            base.Draw(drawingContext);

            //Define each point of rectangle after rotaion
            points = new Point[4];
            points[0] = RotatePoint(Rectangle.TopLeft, CenterPoint); //TopLeft point
            points[1] = RotatePoint(Rectangle.TopRight, CenterPoint);  //TopRight point
            points[2] = RotatePoint(Rectangle.BottomRight, CenterPoint); //BottomRight point
            points[3] = RotatePoint(Rectangle.BottomLeft, CenterPoint); //BottomLeft point

            //var _rect = GetHandleRectangle(1);
            //drawingContext.DrawRectangle(
            //    null,
            //    pen,
            //    _rect);
            //base.Draw(drawingContext);


            // Open the context to use for drawing.          
            MakeGeometryFromPoints(ref points);
            //// Draw.
            //drawingContext.DrawGeometry(null, pen, steamGeometry);
            //base.Draw(drawingContext);
        }

        /// <summary>
        /// Test whether object contains point
        /// </summary>
        public override bool Contains(Point point)
        {
            var a = Angle * System.Math.PI / 180.0;
            double cosa = Math.Cos(a);
            double sina = Math.Sin(a);
            var newPoint = new Point(point.X * cosa - point.Y * sina, point.X * sina + point.Y * cosa);
            if (Angle != 180)
                return this.Rectangle.Contains(newPoint) || steamGeometry.FillContains(point);
            else
                return this.Rectangle.Contains(point);
        }

        /// <summary>
        /// Test whether object intersects with rectangle
        /// </summary>
        public override bool IntersectsWith(Rect rectangle)
        {
            if (Angle == 0)
            {
                return Rectangle.IntersectsWith(rectangle);
            }
            else
            {
                RectangleGeometry rg = new RectangleGeometry(rectangle);    // parameter
                PathGeometry p = Geometry.Combine(rg, steamGeometry, GeometryCombineMode.Intersect, null);

                return (!p.IsEmpty());
            }
        }

        /// <summary>
        /// Serialization support
        /// </summary>
        public override PropertiesGraphicsBase CreateSerializedObject()
        {
            return new PropertiesGraphicsRectangle(this);
        }

        #endregion Overrides

        #region "Poligon" 

        /// <summary>
        /// Rotate point with angle
        /// </summary>
        /// <param name="p"></param>
        /// <param name="CenterPoint"></param>
        /// <returns></returns>
        private Point RotatePoint(Point p, Point CenterPoint)
        {
            var angle = Angle * System.Math.PI / 180.0;
            double cosAngle = Math.Cos(angle);
            double sinAngle = Math.Sin(angle);
            //1. Translate to origin 
            double x1 = p.X - CenterPoint.X;
            double y1 = p.Y - CenterPoint.Y;

            //2. Apply rotation
            double tmp_x1 = x1 * cosAngle - y1 * sinAngle;
            double tmp_y1 = x1 * sinAngle + y1 * cosAngle;

            //3. translate back
            return new Point(tmp_x1 + CenterPoint.X, tmp_y1 + CenterPoint.Y);
        }

        /// <summary>
        /// Rotate point with angle
        /// </summary>
        /// <param name="p"></param>
        /// <param name="CenterPoint"></param>
        /// <returns></returns>
        private Point ReverseRotatePoint(Point p, Point CenterPoint)
        {
            var angle = Angle * System.Math.PI / 180.0;
            double cosAngle = Math.Cos(angle);
            double sinAngle = Math.Sin(angle);
            //1. Translate to origin 
            double x1 = p.X - CenterPoint.X;
            double y1 = p.Y - CenterPoint.Y;

            //2. Apply rotation
            double tmp_x1 = x1 * cosAngle - y1 * sinAngle;
            double tmp_y1 = x1 * sinAngle + y1 * cosAngle;

            //3. translate back
            return new Point(tmp_x1 + CenterPoint.X, tmp_y1 + CenterPoint.Y);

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
        #endregion

        /// <summary>
        /// Hit test.
        /// Return value: -1 - no hit
        ///                0 - hit anywhere
        ///                > 1 - handle number
        /// </summary>
        public override int MakeHitTest(Point point)
        {
            if (IsSelected)
            {
                for (int i = 1; i <= HandleCount; i++)
                {
                    var tmpRectangle = GetHandleNewRectangle(i);
                    var currentCenter = new Point(tmpRectangle.Left + (tmpRectangle.Width / 2), tmpRectangle.Top + (tmpRectangle.Height / 2));
                    RectangleGeometry geometry = new RectangleGeometry(tmpRectangle);
                    RotateTransform rotateTransform = new RotateTransform(graphicsAngle, currentCenter.X, currentCenter.Y);
                    geometry.Transform = rotateTransform;
                    if (geometry.FillContains(point))
                        return i;
                }
            }

            if (Contains(point))
                return 0;

            return -1;
        }

        /// <summary>
        /// Get handle rectangle from point
        /// </summary>
        public Rect GetHandleNewRectangle(int handleNumber)
        {
            Point point = GetPointAfterRotate(handleNumber);
            // Handle rectangle should have constant size, except of the case
            // when line is too width.
            double size = Math.Max(HandleSize / graphicsActualScale, ActualLineWidth * 1.1);

            return new Rect(point.X - size / 2, point.Y - size / 2,
                size, size);
        }

        private Point GetPointAfterRotate(int handleNumber)
        {
            Point _point = new Point(0, 0);
            Point CenterPoint = new Point(Rectangle.Left + (Rectangle.Width / 2), Rectangle.Top + (Rectangle.Height / 2));
            double xCenter, yCenter;
            xCenter = (rectangleRight + rectangleLeft) / 2;
            yCenter = (rectangleBottom + rectangleTop) / 2;

            switch (handleNumber)
            {
                case 1:
                    _point = points[0];//topLeft
                    break;
                case 2:
                    _point = RotatePoint(new Point(xCenter, rectangleTop), CenterPoint);
                    break;
                case 3:
                    _point = points[1]; //topRight
                    break;
                case 4:
                    _point = RotatePoint(new Point(rectangleRight, yCenter), CenterPoint);
                    break;
                case 5:
                    _point = points[2];//bottomRight
                    break;
                case 6:
                    _point = RotatePoint(new Point(xCenter, rectangleBottom), CenterPoint);
                    break;
                case 7:
                    _point = points[3];//bottomLeft
                    break;
                case 8:
                    _point = RotatePoint(new Point(rectangleLeft, yCenter), CenterPoint);
                    break;
            }
            return _point;
        }

        /// <summary>
        /// Move handle to new point (resizing)
        /// </summary>
        public override void MoveHandleTo(Point point, int handleNumber)
        {
            switch (handleNumber)
            {
                case 1:
                    rectangleLeft = point.X;
                    rectangleTop = point.Y;
                    break;
                case 2:
                    rectangleTop = point.Y;
                    break;
                case 3:
                    rectangleRight = point.X;
                    rectangleTop = point.Y;
                    break;
                case 4:
                    //double scaleFactor = GetScaleFactor(point);
                    //rectangleRight = point.X;
                    Point newCenterPoint = GetNewCenterPoint(point);
                    rectangleRight = newCenterPoint.X + newCenterPoint.X -rectangleLeft;
                    break;
                case 5:
                    rectangleRight = point.X;
                    rectangleBottom = point.Y;
                    break;
                case 6:
                    rectangleBottom = point.Y;
                    break;
                case 7:
                    rectangleLeft = point.X;
                    rectangleBottom = point.Y;
                    break;
                case 8:
                    rectangleLeft = point.X;
                    break;
            }

            RefreshDrawing();
        }

        //1.
        //Find rotate point from point P(x,y) in rectangle and center point of rectangle Center(x,y) With rotate Angle
        // X' = (P.x - Center.x)*cosAngle - (P.y - Center.y)*sinAngle + Center.x
        // Y' = (P.x - Center.x)*sinAngle + (P.y - Center.y)*cosAngle + Center.y

        //2.
        // aX + bY = c
        // a'X + b'Y = c'
        //=> X = c/a - (b*Y)/a
        //=> Y = (c' - ca'/a)/(b'-ba'/a)

        //3. Find origin point Origin(X,Y)        RotatePoint Rotate(x,y)  center point Center(x,y) rotate Angle
        // cosAngle * X - sinAngle * Y = Rotate.x + Center.x * cosAngle - Center.y * sinAngle - Center.x
        // sinAngle * X - cosAngle * Y = Rotate.y + Center.x * sinAngle + Center.y * cosAngle - Center.y
        // a = cosAngle;        b = -sinAngle;           c = Rotate.x + Center.x * cosAngle - Center.y * sinAngle - Center.x
        // a'= sinAngle;        b'= -cosAngle;           c = Rotate.y + Center.x * sinAngle + Center.y * cosAngle - Center.y

        //1. Center point O(Ox,Oy) 		Tọa độ điểm kéo resize trên màn hình K(Kx,Ky)		=> đỉnh tam giác vuông H(Kx, Oy)
        //2. Tìm tọa độ điểm G'(Kx,y) nối O(Ox,Oy) với G' nằm trên đường thẳng nối O(Ox, Oy) và OG' song song với 2 cạnh của rectangle G'(G'x, G'y) nằm trên OF'
        // + có góc rotate Angle
        //3. Tìm scale: E'G' = EF' * scale => scale		 (E'x,E'y)	F'(F'x,F'y)  G'(Kx,y) từ 2.	F' là trung điểm B'C' trong rectangle đã rotate theo góc Angle
        // //4. Tìm O' là tọa độ trọng tâm mới của rectangle sau resize
        // + EO' = EO * scale(rectangle cũ)			Or E'O' = E'O * scale (rectangle mới sau khi rotate Angle)
        // + có góc rotate Angle
        // => O'(O'x, O'y)

        //5. 	+ EO' = EO * scale(rectangle cũ)  O' là tọa độ trọng tâm mới của rectangle  Oy = O'y => O'x

        public Point GetRotatePointWhenResize(Point resizePoint)
        {
            var angle = Angle * System.Math.PI / 180.0;
            double cosAngle = Math.Cos(angle);
            double sinAngle = Math.Sin(angle);
            Point CenterPoint = new Point(Rectangle.Left + (Rectangle.Width / 2), Rectangle.Top + (Rectangle.Height / 2));
            //Y^2 -2CenterY*Y + CenterY^2 - (sinAngle^2/cosAngle^2)*(CenterX-resizePoint.X)^2 = 0
            double a = 1;
            double b = -2 * CenterPoint.Y;
            double c = -(Math.Pow(sinAngle, 2) / Math.Pow(cosAngle, 2)) * Math.Pow((CenterPoint.X - resizePoint.X), 2) + Math.Pow(CenterPoint.Y, 2);
            QuadraticResult result = Quadratic(a, b, c);
            if (resizePoint.Y < CenterPoint.Y)
                return new Point(resizePoint.X, result.Value1);
            else
                return new Point(resizePoint.X, result.Value2);
        }

        private double GetScaleFactor(Point resizePoint)
        {
            Point CenterPoint = new Point(Rectangle.Left + (Rectangle.Width / 2), Rectangle.Top + (Rectangle.Height / 2));
            Point Epoint = RotatePoint(new Point(Rectangle.Left, Rectangle.Top + Rectangle.Height/2), CenterPoint);
            Point Fpoint = RotatePoint(new Point(Rectangle.Right, Rectangle.Top + Rectangle.Height / 2), CenterPoint);
            Point Gpoint = GetRotatePointWhenResize(resizePoint);
            double a = Math.Pow((Epoint.X - Gpoint.X), 2) + Math.Pow((Epoint.Y - Gpoint.Y), 2);
            double b = Math.Pow((Epoint.X - Fpoint.X), 2) + Math.Pow((Epoint.Y - Fpoint.Y), 2);
            return Math.Sqrt(a/b);
        }

        private Point GetNewCenterPoint(Point resizePoint)
        {
            //EO' = EO * scale;
            Point CenterPoint = new Point(Rectangle.Left + (Rectangle.Width / 2), Rectangle.Top + (Rectangle.Height / 2));
            Point Epoint = RotatePoint(new Point(Rectangle.Left, Rectangle.Top + Rectangle.Height / 2), CenterPoint);
            //X^2 -2Epoint.x*X + Epoint.x^2 - ((Epoint.x - CenterX)^2 + (Epoint.y-CenterY)^2)*scaleFactor^2 = 0
            double scaleFactor = GetScaleFactor(resizePoint);
            double a = 1;
            double b = -2 * Epoint.X;
            double c = Math.Pow(Epoint.X, 2) - Math.Pow(scaleFactor, 2) * (Math.Pow((Epoint.X - CenterPoint.X), 2) + Math.Pow((Epoint.Y - CenterPoint.Y), 2));
            QuadraticResult result = Quadratic(a, b, c);
            return new Point(result.Value1,CenterPoint.Y);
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
    }
}
