[OpenPDF Tutorial](Tutorial)

Cryptographically sign a PDF.

## Example

See
[Signing](https://github.com/LibrePDF/OpenPDF/blob/master/pdf-toolbox/src/test/java/com/lowagie/examples/objects/Signing.java)
in the
[pdf-toolbox](https://github.com/LibrePDF/OpenPDF/tree/master/pdf-toolbox):

1. Create a file named `VisibleSignature.pdf` in the current directory.
2. Add an unverified visible signature.
3. Create a file named `InvisibleSignature.pdf` in the current directory.
4. Add an unverified invisible signature.
5. Extract a verified signature from a PDF that has been signed with a certificate.

> :warning: To create a verified signature, a valid certificate must be acquired from a certificate authority and a
> private key must be installed. See the `PdfStamper` Javadoc for details.
