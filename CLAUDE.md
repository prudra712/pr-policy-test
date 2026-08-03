# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a **security testing repository** containing intentionally vulnerable Java servlet code for testing SAST (Static Application Security Testing) and SCA (Software Composition Analysis) tools, specifically focused on reachability analysis.

**IMPORTANT**: The code in `SastScaIssue/` contains deliberate security vulnerabilities (SQL injection, etc.) for testing purposes. These are NOT production-quality examples and should never be used as templates for real applications.

## Build and Development Commands

This is a Maven-based Java web application (WAR packaging).

### Build Commands
```bash
# Build the project from the SastScaIssue directory
cd SastScaIssue
mvn clean install

# Build without running tests
mvn clean install -DskipTests

# Compile only
mvn compile

# Package as WAR file
mvn package
```

### Testing
```bash
# Run all tests (TestNG)
cd SastScaIssue
mvn test

# Run specific test
mvn test -Dtest=YourTestClass
```

### Cleaning
```bash
# Clean build artifacts
cd SastScaIssue
mvn clean
```

## Code Architecture

### Project Structure
- **SastScaIssue/**: Main Maven project containing security test cases
  - **src/com/synopsys/reachability/**: All test servlets demonstrating different vulnerability reachability scenarios
  - **WebContent/**: Web application content (META-INF, WEB-INF with web.xml)
  - **pom.xml**: Maven build configuration
  - **target/**: Compiled classes and WAR file (generated)

### Technology Stack
- **Java 1.8** (source and target compatibility)
- **Servlet API 3.0.1**
- **Maven** for build management
- **WAR packaging** for deployment

### Dependencies
- javax.servlet-api 3.0.1
- Apache commons-lang 2.6
- coverity-escapers 1.1 (for escaping utilities)
- rest-assured 2.9.0
- org.json 20190722
- TestNG 7.0.0 (test scope)
- Log4j 2.12.1 / SLF4J 1.7.28 (logging)

### Test Servlet Patterns

All servlets in `src/com/synopsys/reachability/` follow similar patterns but test different vulnerability reachability scenarios:

1. **SameFunction**: Source and sink in same function (direct vulnerability)
2. **DifferentFunctions**: Source and sink in different functions (interprocedural flow)
3. **DifferentFunctionsEscaper**: Uses StringEscapeUtils.escapeSql() to escape tainted input
4. **DifferentFunctionsEscaperCSL**: Uses Coverity Security Library escapers
5. **DifferentFunctionsEscaperAfter**: Escaping applied after the vulnerability point
6. **DiffFunctionsCondionalParam**: Conditional flow based on request parameter
7. **DiffFunctionsCondionalParamOrAlwaysTrue**: Condition that's always true (OR logic)
8. **DiffFunctionsCondionalParamAndAlwaysFalse**: Condition that's always false (AND logic)
9. **DiffFunctionsConstant**: Uses constant in always-true condition
10. **DiffFunctionsExpression**: Complex expression in condition
11. **DiffFunctionsStringExpression**: String-based expression evaluation
12. **DiffFunctionsNegativeCond**: Negative condition logic
13. **DiffFunctionsNegativeCondFunc**: Negative condition with function call
14. **DifferentFunctionsRegexAll**: Regex-based validation
15. **DifferentFunctionsReassign**: Variable reassignment in flow
16. **DifferentFunctionsIntermediate**: Multiple intermediate function calls
17. **DifferentFunctionsObject**: Object-based parameter passing

### Common Servlet Pattern

Each servlet extends `HttpServlet` and typically:
1. Receives untrusted input via `request.getParameter("evilParam")`
2. Passes it through various transformations/conditions
3. Uses it in a SQL query (sink point) - **intentionally vulnerable for testing**

Example flow:
```java
doGet() -> getParameter("evilParam") -> goToSQL(param) -> executeQuery()
```

## Working with This Codebase

### Testing Security Tools
This repository is designed for testing SAST/SCA tools' ability to:
- Detect SQL injection vulnerabilities
- Trace data flow across function boundaries
- Handle conditional logic and dead code
- Recognize proper vs improper escaping
- Analyze interprocedural reachability

### Analyzing Vulnerability Flows
When examining a servlet, identify:
1. **Source**: `request.getParameter("evilParam")` in doGet()
2. **Transformations**: Any escaping, conditions, or reassignments
3. **Sink**: `st.executeQuery()` with string concatenation
4. **Expected behavior**: Whether the vulnerability should be reachable

### Maven Project Location
All Maven commands must be run from the `SastScaIssue/` directory, not from the repository root.