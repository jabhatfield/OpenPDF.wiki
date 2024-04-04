[OpenPDF Tutorial](https://github.com/LibrePDF/OpenPDF/wiki/Tutorial)

Below code snippet will create a PDF with Header and Footer (with page number)
* important step setting margins. based on the header and footer content, change the margin size
* Instead of HeaderFooter class use PdfPageEventHelper

### Code snippet
```
import com.lowagie.text.*;
import com.lowagie.text.pdf.*;

import java.io.FileNotFoundException;
import java.io.FileOutputStream;

public class HeaderAndFooterExample {

    public static void main(String[] args) throws DocumentException, FileNotFoundException {

        // important step setting margins. based on the header and footer conent change the margin size
        Document document = new Document(PageSize.A4, 36, 36, 65, 36);

        PdfWriter writer = PdfWriter.getInstance(document, new FileOutputStream("HeaderAndFooterExample.pdf"));
        writer.setPageEvent(new HeaderAndFooterPageEventHelper());
        document.open();

        Paragraph page1Body = new Paragraph("Page one content.");
        page1Body.setAlignment(Element.ALIGN_CENTER);
        document.add(page1Body);

        document.newPage();
        Paragraph page2Body = new Paragraph("Page two content.");
        page2Body.setAlignment(Element.ALIGN_CENTER);
        document.add(page2Body);

        document.close();
        writer.close();
    }
}

class HeaderAndFooterPageEventHelper extends PdfPageEventHelper {

    @Override
    public void onStartPage(PdfWriter writer, Document document) {

        /* Header */
        PdfPTable table = new PdfPTable(3);
        table.setTotalWidth(510);
        table.setWidths(new int[]{38, 36, 36});
        table.getDefaultCell().setHorizontalAlignment(Element.ALIGN_CENTER);
        table.getDefaultCell().setPaddingBottom(5);
        table.getDefaultCell().setBorder(Rectangle.BOTTOM);

        PdfPCell emptyCell = new PdfPCell(new Paragraph(""));
        emptyCell.setBorder(Rectangle.NO_BORDER);

        // Row#1 having 1 empty cell, 1 title cell and empty cell.
        table.addCell(emptyCell);
        Paragraph title =  new Paragraph("Grogu Inc.", new Font(Font.COURIER, 20, Font.BOLD));
        PdfPCell titleCell = new PdfPCell(title);
        titleCell.setPaddingBottom(10);
        titleCell.setHorizontalAlignment(Element.ALIGN_CENTER);
        titleCell.setBorder(Rectangle.NO_BORDER);
        table.addCell(titleCell);
        table.addCell(emptyCell);

        //Row#2 having 3 cells
        Font cellFont = new Font(Font.HELVETICA, 8);
        table.addCell(new Paragraph("Phone Number: 888-999-0000", cellFont));
        table.addCell(new Paragraph("Address : 333, Manhattan, New York", cellFont));
        table.addCell(new Paragraph("Website : http://grogu-yoda.com", cellFont));

        // write the table on PDF
        table.writeSelectedRows(0, -1, 34, 828, writer.getDirectContent());
    }

    @Override
    public void onEndPage(PdfWriter writer, Document document) {

        /* Footer */
        PdfPTable table = new PdfPTable(2);
        table.setTotalWidth(510);
        table.setWidths(new int[]{50,50});
        // Magic about default cell - if you add styling to default cell it will apply to all cells except cells added using addCell(PdfPCell) method.
        table.getDefaultCell().setPaddingBottom(5);
        table.getDefaultCell().setBorder(Rectangle.TOP);

        Paragraph title =  new Paragraph("Grogu Inc.", new Font(Font.HELVETICA, 10));
        PdfPCell titleCell = new PdfPCell(title);
        titleCell.setPaddingTop(4);
        titleCell.setHorizontalAlignment(Element.ALIGN_LEFT);
        titleCell.setBorder(Rectangle.TOP);
        table.addCell(titleCell);

        Paragraph pageNumberText =  new Paragraph("Page "+document.getPageNumber(), new Font(Font.HELVETICA, 10));
        PdfPCell pageNumberCell = new PdfPCell(pageNumberText);
        pageNumberCell.setPaddingTop(4);
        pageNumberCell.setHorizontalAlignment(Element.ALIGN_RIGHT);
        pageNumberCell.setBorder(Rectangle.TOP);
        table.addCell(pageNumberCell);

        // write the table on PDF
        table.writeSelectedRows(0, -1, 34, 36, writer.getDirectContent());
    }
}

```


### Output Screenshots :

![image](https://user-images.githubusercontent.com/25859158/233732763-2ae00fd5-3cd4-41d7-99c5-2e6bcb4d83f4.png)
![image](https://user-images.githubusercontent.com/25859158/233732639-5b97c102-b46a-4eca-9eb8-c69b9b24029d.png)

Output PDF :
[HeaderAndFooterExample.pdf](https://github.com/LibrePDF/OpenPDF/files/11299215/HeaderAndFooterExample.pdf)

Similar example you can find it here using itext library : https://memorynotfound.com/adding-header-footer-pdf-using-itext-java