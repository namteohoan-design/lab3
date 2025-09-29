# lab3
lab3
using System;
using System.Drawing;
using System.Drawing.Text;
using System.Linq;
using System.Windows.Forms;

namespace Lab03_02
{
    public partial class Form1 : Form
    {
        private string currentFile = "";
        private bool _updatingControls = false;

        public Form1()
        {
            InitializeComponent();

          
            this.Load += Form1_Load;

            btnNew.Click += btnNew_Click;
            btnOpen.Click += btnOpen_Click;
            btnSave.Click += btnSave_Click;

            btnBold.Click += btnBold_Click;
            btnItalic.Click += btnItalic_Click;
            btnUnderline.Click += btnUnderline_Click;

            cmbFonts.SelectedIndexChanged += cmbFonts_SelectedIndexChanged;
            cmbSize.SelectedIndexChanged += cmbSize_SelectedIndexChanged;

            richText.TextChanged += richText_TextChanged;
            richText.SelectionChanged += richText_SelectionChanged;

            menuNew.Click += menuNew_Click;
            menuOpen.Click += menuOpen_Click;
            menuSave.Click += menuSave_Click;
            menuExit.Click += menuExit_Click;
            menuFont.Click += menuFont_Click;
        }

        private void Form1_Load(object sender, EventArgs e)
        {
            InstalledFontCollection ifc = new InstalledFontCollection();
            foreach (FontFamily ff in ifc.Families.OrderBy(f => f.Name))
            {
                cmbFonts.Items.Add(ff.Name);
            }

          
            int[] sizes = { 8, 9, 10, 11, 12, 14, 16, 18, 20, 22, 24, 26, 28, 36, 48, 72 };
            foreach (int s in sizes)
                cmbSize.Items.Add(s.ToString());

            
            _updatingControls = true;
            cmbFonts.SelectedItem = "Tahoma";
            cmbSize.SelectedItem = "14";
            richText.Font = new Font("Tahoma", 14);
            _updatingControls = false;

            if (lblStatus != null) lblStatus.Text = "Tổng số từ: 0";


            btnBold.CheckOnClick = true;
            btnItalic.CheckOnClick = true;
            btnUnderline.CheckOnClick = true;
        }

        private void NewFile()
        {
            richText.Clear();
            _updatingControls = true;
            cmbFonts.SelectedItem = "Tahoma";
            cmbSize.SelectedItem = "14";
            richText.Font = new Font("Tahoma", 14);
            _updatingControls = false;
            currentFile = "";
            if (lblStatus != null) lblStatus.Text = "Tổng số từ: 0";
        }

        private void btnNew_Click(object sender, EventArgs e) => NewFile();

        private void OpenFile()
        {
            OpenFileDialog ofd = new OpenFileDialog();
            ofd.Filter = "Rich Text Format|*.rtf|Text Files|*.txt";
            if (ofd.ShowDialog() == DialogResult.OK)
            {
                try
                {
                    if (ofd.FileName.EndsWith(".rtf", StringComparison.OrdinalIgnoreCase))
richText.LoadFile(ofd.FileName, RichTextBoxStreamType.RichText);
                    else
                        richText.LoadFile(ofd.FileName, RichTextBoxStreamType.PlainText);

                    currentFile = ofd.FileName;
                }
                catch (Exception ex)
                {
                    MessageBox.Show("Lỗi khi mở file: " + ex.Message);
                }
            }
        }

        private void btnOpen_Click(object sender, EventArgs e) => OpenFile();

        private void SaveFile()
        {
            try
            {
                if (string.IsNullOrEmpty(currentFile))
                {
                    SaveFileDialog sfd = new SaveFileDialog();
                    sfd.Filter = "Rich Text Format|*.rtf";
                    sfd.DefaultExt = "rtf";
                    if (sfd.ShowDialog() == DialogResult.OK)
                    {
                        richText.SaveFile(sfd.FileName, RichTextBoxStreamType.RichText);
                        currentFile = sfd.FileName;
                        MessageBox.Show("Lưu thành công!");
                    }
                }
                else
                {
                    richText.SaveFile(currentFile, RichTextBoxStreamType.RichText);
                    MessageBox.Show("Lưu thành công!");
                }
            }
            catch (Exception ex)
            {
                MessageBox.Show("Lỗi khi lưu file: " + ex.Message);
            }
        }

        private void btnSave_Click(object sender, EventArgs e) => SaveFile();

       
        private void menuNew_Click(object sender, EventArgs e) => btnNew.PerformClick();
        private void menuOpen_Click(object sender, EventArgs e) => btnOpen.PerformClick();
        private void menuSave_Click(object sender, EventArgs e) => btnSave.PerformClick();
        private void menuExit_Click(object sender, EventArgs e) => this.Close();

      
        private void menuFont_Click(object sender, EventArgs e)
        {
            FontDialog fontDlg = new FontDialog();
            fontDlg.ShowColor = true;
            fontDlg.ShowApply = false;
           
            fontDlg.Font = richText.SelectionFont ?? richText.Font;
            fontDlg.Color = richText.SelectionColor;

            if (fontDlg.ShowDialog() == DialogResult.OK)
            {
                richText.SelectionFont = fontDlg.Font;
                richText.SelectionColor = fontDlg.Color;
            }
        }

        
        private void btnBold_Click(object sender, EventArgs e) => ChangeFontStyle(FontStyle.Bold);
        private void btnItalic_Click(object sender, EventArgs e) => ChangeFontStyle(FontStyle.Italic);
        private void btnUnderline_Click(object sender, EventArgs e) => ChangeFontStyle(FontStyle.Underline);

        private void ChangeFontStyle(FontStyle style)
        {
            Font baseFont = richText.SelectionFont ?? richText.Font;
            FontStyle newStyle;
if ((baseFont.Style & style) == style)
                newStyle = baseFont.Style & ~style; 
            else
                newStyle = baseFont.Style | style; 

            richText.SelectionFont = new Font(baseFont.FontFamily, baseFont.Size, newStyle);

          
            btnBold.Checked = (newStyle & FontStyle.Bold) != 0;
            btnItalic.Checked = (newStyle & FontStyle.Italic) != 0;
            btnUnderline.Checked = (newStyle & FontStyle.Underline) != 0;
        }

       
        private void cmbFonts_SelectedIndexChanged(object sender, EventArgs e)
        {
            if (_updatingControls) return;
            ApplyFontFromCombos();
        }

        private void cmbSize_SelectedIndexChanged(object sender, EventArgs e)
        {
            if (_updatingControls) return;
            ApplyFontFromCombos();
        }

        private void ApplyFontFromCombos()
        {
            if (cmbFonts.SelectedItem == null || cmbSize.SelectedItem == null) return;
            string fontName = cmbFonts.SelectedItem.ToString();
            if (!float.TryParse(cmbSize.SelectedItem.ToString(), out float size)) return;

            FontStyle style = richText.SelectionFont?.Style ?? FontStyle.Regular;
            try
            {
                richText.SelectionFont = new Font(fontName, size, style);
            }
            catch
            {
                
            }
        }

 
        private void richText_TextChanged(object sender, EventArgs e)
        {
            int count = 0;
            string txt = richText.Text;
            if (!string.IsNullOrWhiteSpace(txt))
            {
                count = txt.Split(new char[] { ' ', '\t', '\n', '\r' }, StringSplitOptions.RemoveEmptyEntries).Length;
            }
            if (lblStatus != null) lblStatus.Text = "Tổng số từ: " + count;
        }

       
        private void richText_SelectionChanged(object sender, EventArgs e)
        {
            _updatingControls = true;
            Font f = richText.SelectionFont ?? richText.Font;
           
            if (cmbFonts.Items.Contains(f.FontFamily.Name))
                cmbFonts.SelectedItem = f.FontFamily.Name;

            string sSize = ((int)f.Size).ToString();
            if (cmbSize.Items.Contains(sSize))
                cmbSize.SelectedItem = sSize;

            btnBold.Checked = f.Bold;
            btnItalic.Checked = f.Italic;
            btnUnderline.Checked = f.Underline;
            _updatingControls = false;
        }
    }
}
