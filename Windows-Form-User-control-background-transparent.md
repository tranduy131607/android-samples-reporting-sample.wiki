using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Drawing;
using System.Data;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;
using System.ComponentModel.Design;

namespace WindowsFormsApp1
{
    [Designer("System.Windows.Forms.Design.ParentControlDesigner, System.Design", typeof(IDesigner))]
    public partial class UserControl1 : UserControl
    {
        public UserControl1()
        {
            InitializeComponent();
        }

        private void UserControl1_Load(object sender, EventArgs e)
        {
            this.BackColor = Color.FromArgb(0, Color.Black);
        }
    }
}

//https://www.youtube.com/watch?v=NInzFQ-yZHE
//https://www.youtube.com/watch?v=LGqaUhO0oZM
Label1.BackColor = Color.Transparent

//https://stackoverflow.com/questions/32400320/any-trick-to-use-opacity-on-a-panel-in-visual-studio-window-form
//http://www.nullskull.com/q/10128123/make-panel-transparent.aspx
//https://www.codeguru.com/csharp/.net/net_general/creating-a-.net-transparent-panel.html
//https://bytes.com/topic/c-sharp/answers/905282-transparent-usercontrol-background
//https://www.c-sharpcorner.com/article/making-transparent-controls-using-gdi-and-C-Sharp/
