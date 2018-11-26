# Input 模拟文件上传
## 1.实现方法：
  import XLSX from 'xlsx';<br/>
  `<input type="file" id="fileupload" onChange={this.execlHandler.bind(this)} />`<br/>
  execlHandler = event => {
    <br/>const file = event.target.files[0];
    <br/>const reader = new FileReader();

    reader.onload = e => {
      const data = e.target.result;
      const workbook = XLSX.read(data, {
        type: 'binary',
      });

      workbook.SheetNames.forEach(sheetName => {
        const XLRowObject = XLSX.utils.sheet_to_row_object_array(workbook.Sheets[sheetName]);
        // TODO 提交数据到后台
        this.setState({
          content: XLRowObject,
        });
      });
    };

    reader.onerror = ex => {
      console.log(ex);
    };

    reader.readAsBinaryString(file);
  };
## 2.上传第二次不能上传同一文件解决方法：
  document.getElementById('fileupload').value = '';