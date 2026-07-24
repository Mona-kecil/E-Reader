# E-Reader

E-Reader is a software application for reading ebooks. This glossary defines the shared product language used while planning it.

## Language

**E-Reader**:
The software application being designed for reading ebooks, not a physical reading device.
_Avoid_: E-reader device, ebook reader device

**Reader**:
A person who uses E-Reader to read ebooks. The product's first primary Reader is its creator.
_Avoid_: User

**Library**:
The authoritative collection of Books stored by E-Reader on its self-hosted server.
_Avoid_: Catalog, bookstore

**Book**:
A readable item in the Library, supplied in v1 as one DRM-free PDF or EPUB file.
_Avoid_: Document, asset

**Available Offline**:
A device-specific Book state indicating that the Book can be read without reaching the server. Removing the browser's site data removes this local availability but not the Book in the Library.
_Avoid_: Exported, server copy

**PDF Reading**:
Fixed-layout reading that preserves the pages of a PDF and uses page navigation and zoom.
_Avoid_: Reflowable PDF

**EPUB Reading**:
Reflowable reading in which text adapts to the Reader's typography and screen settings.
_Avoid_: Fixed-layout reading

**Reader Controls**:
The temporary navigation and display controls revealed over the reading surface when the Reader clicks or taps it.
_Avoid_: Editor, editing controls

**Reader Shell**:
The shared reading interface used for both PDF Reading and EPUB Reading. Its common controls remain consistent while format-specific controls appear only when relevant.
_Avoid_: PDF reader, EPUB reader

**Reader Shell Layout**:
A selectable spatial arrangement of the Reader Shell that changes where Reader Controls and page navigation live without creating a separate reader or reading state.
_Avoid_: Reader mode, theme, PDF reader, EPUB reader

**Paginated Reading**:
The v1 navigation model in which Previous and Next move by one PDF page or one EPUB viewport.
_Avoid_: Continuous reading, scrolling mode

**Resume Position**:
The format-native place where a Book opens next: a PDF page or a stable EPUB passage anchor. It may move backward during rereading and synchronizes across browsers.
_Avoid_: Bookmark, Reading Progress

**Reading Progress**:
The furthest intentionally displayed position in a Book, presented as a stable percentage that does not decrease during rereading.
_Avoid_: Resume Position, percent read
