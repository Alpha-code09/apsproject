🚀 Enhanced Search Engine (C++)
A powerful C++17-based search engine featuring full-text search, autocomplete suggestions, spell checking, and index persistence. Designed with modular components and modern C++ best practices.
✨ Features
🔎 Full-Text Search using TF-IDF ranking
⚡ Autocomplete Suggestions powered by a Trie data structure
📝 Spell Checking & Correction
📦 Document Indexing & Compression
💾 Save / Load Index Functionality
🧪 Unit Testing with Google Test

🛠 Requirements
C++17 compatible compiler
CMake 3.10+
Google Test (automatically downloaded during build)

🏗 Building the Project
Plain text
ANTLR4
Bash
C
C#
CSS
CoffeeScript
CMake
Dart
Django
Docker
EJS
Erlang
Git
Go
GraphQL
Groovy
HTML
Java
JavaScript
JSON
JSX
Kotlin
LaTeX
Less
Lua
Makefile
Markdown
MATLAB
Markup
Objective-C
Perl
PHP
PowerShell
.properties
Protocol Buffers
Python
R
Ruby
Sass (Sass)
Sass (Scss)
Scheme
SQL
Shell
Swift
SVG
TSX
TypeScript
WebAssembly
YAML
XML

# Create build directory
mkdir build && cd build


# Configure CMake
cmake ..


# Build the project
cmake --build .


# Run tests
ctest



▶️ Running the Search Engine
After building:
Plain text
ANTLR4
Bash
C
C#
CSS
CoffeeScript
CMake
Dart
Django
Docker
EJS
Erlang
Git
Go
GraphQL
Groovy
HTML
Java
JavaScript
JSON
JSX
Kotlin
LaTeX
Less
Lua
Makefile
Markdown
MATLAB
Markup
Objective-C
Perl
PHP
PowerShell
.properties
Protocol Buffers
Python
R
Ruby
Sass (Sass)
Sass (Scss)
Scheme
SQL
Shell
Swift
SVG
TSX
TypeScript
WebAssembly
YAML
XML

./search_engine



💻 Available Commands
CommandDescriptionadd <file>Add a document to the search enginesearch <query>Search for documentscomplete <prefix>Get autocomplete suggestionsspell <word>Get spelling suggestionssave <file>Save index to fileload <file>Load index from filequitExit the program
📌 Example Usage
Plain text
ANTLR4
Bash
C
C#
CSS
CoffeeScript
CMake
Dart
Django
Docker
EJS
Erlang
Git
Go
GraphQL
Groovy
HTML
Java
JavaScript
JSON
JSX
Kotlin
LaTeX
Less
Lua
Makefile
Markdown
MATLAB
Markup
Objective-C
Perl
PHP
PowerShell
.properties
Protocol Buffers
Python
R
Ruby
Sass (Sass)
Sass (Scss)
Scheme
SQL
Shell
Swift
SVG
TSX
TypeScript
WebAssembly
YAML
XML

# Add a document
add documents/sample.txt


# Search for documents
search machine learning


# Get autocomplete suggestions
complete mach


# Get spelling suggestions
spell learningg



🗂 Project Structure
Plain text
ANTLR4
Bash
C
C#
CSS
CoffeeScript
CMake
Dart
Django
Docker
EJS
Erlang
Git
Go
GraphQL
Groovy
HTML
Java
JavaScript
JSON
JSX
Kotlin
LaTeX
Less
Lua
Makefile
Markdown
MATLAB
Markup
Objective-C
Perl
PHP
PowerShell
.properties
Protocol Buffers
Python
R
Ruby
Sass (Sass)
Sass (Scss)
Scheme
SQL
Shell
Swift
SVG
TSX
TypeScript
WebAssembly
YAML
XML

.
├── include/        # Header files
├── src/            # Source files
├── test/           # Unit tests
├── docs/           # Documentation
├── CMakeLists.txt  # Build configuration
└── README.md       # Project overview



🧠 Implementation Overview
The search engine is composed of modular components:
InvertedIndex – Efficient document retrieval
TFIDFCalculator – Ranking search results
Trie – Autocomplete functionality
SpellCorrector – Spelling suggestions
HuffmanCompression – Index compression

Each component is designed for scalability, clarity, and performance.
📄 License
This project is licensed under the MIT License.


