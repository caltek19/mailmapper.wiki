**mailMAPPER** provides an "ETL" (extract, transform, load) solution that extracts emails and their attachments, converts them to PDF/A, and uploads them to Paperless-ngx. PDF email attachments may be merged or uploaded as separate PDFs. A table of contents is automatically created.

Sender, forwarder, recipient, subject, etc. are parsed. True PDFs with mislabeled or missing extensions are renamed and included. PDFs available via shared links are downloaded and included. Non-PDF attachments—as well as invalid, corrupt, or malformed PDFs, PDFs behind non-public shared links, and other unsupported items—are logged. The original email and any forwarding email are separately rendered as text-only PDFs and appended.

Relevant data about the email is added as searchable custom fields in Paperless-ngx and also rendered as a separate ETL Notes appended to the PDF.


