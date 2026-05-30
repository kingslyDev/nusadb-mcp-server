# NusaDB MCP

> **One MCP. Every Database.**

NusaDB MCP is an enterprise-grade universal database server for the Model Context Protocol (MCP), enabling AI assistants and developer tools to interact with multiple database platforms through a single, unified MCP interface.

Instead of installing and maintaining separate MCP servers for each database technology, NusaDB MCP provides a consistent and scalable integration layer across multiple relational database systems.

---

## Why NusaDB MCP?

Most database MCP servers are tightly coupled to a single database engine.

NusaDB MCP eliminates that complexity by providing a unified architecture that works across multiple enterprise database platforms, reducing operational overhead and simplifying AI-to-database connectivity.

### Traditional Approach

```text
SQL Server  -> SQL Server MCP
PostgreSQL  -> PostgreSQL MCP
MySQL       -> MySQL MCP
MariaDB     -> MariaDB MCP
```

### NusaDB Approach

```text
SQL Server
PostgreSQL
MySQL
MariaDB
     │
     ▼
 NusaDB MCP
     │
     ▼
AI Agents & MCP Clients
```

---

## Key Features

### Universal Database Support

Connect to multiple database engines through a single MCP server.

Supported providers:

- Microsoft SQL Server
- PostgreSQL
- MySQL
- MariaDB

Planned providers:

- Oracle Database
- SQLite
- CockroachDB
- Amazon Aurora
- Other enterprise database platforms

---

### Enterprise-Grade Architecture

Built with extensibility, maintainability, and scalability in mind.

- Provider-based architecture
- Unified database abstraction layer
- Consistent MCP interface
- Production-ready deployment model
- Enterprise integration friendly

---

### AI-Native Design

Designed specifically for AI-powered workflows.

Compatible with:

- Claude Code
- Claude Desktop
- Cursor
- Windsurf
- ChatGPT Desktop
- VS Code MCP Clients
- Any MCP-compatible platform

---

### Unified Developer Experience

No need to learn different MCP servers for different databases.

Use the same MCP tools regardless of whether you're working with:

- SQL Server
- PostgreSQL
- MySQL
- MariaDB

---

### Schema Discovery

Explore and understand database structures with ease.

Capabilities include:

- Database inspection
- Table discovery
- Column metadata
- Relationship mapping
- Schema exploration

---

## Installation

```bash
npm install -g nusadb-mcp
```

Or run directly:

```bash
npx nusadb-mcp
```

---

## Configuration

Example:

```env
DB_TYPE=sqlserver
DB_SERVER=localhost
DB_PORT=1433
DB_DATABASE=mydatabase
DB_USER=sa
DB_PASSWORD=password
```

PostgreSQL:

```env
DB_TYPE=postgres
DB_SERVER=localhost
DB_PORT=5432
DB_DATABASE=mydatabase
DB_USER=postgres
DB_PASSWORD=password
```

MySQL:

```env
DB_TYPE=mysql
DB_SERVER=localhost
DB_PORT=3306
DB_DATABASE=mydatabase
DB_USER=root
DB_PASSWORD=password
```

## License

MIT License

---

## Contributing

NusaDB MCP is built for the community and driven by open collaboration.

Whether you're a student, hobbyist, database engineer, AI enthusiast, or open-source contributor, you're welcome here.

We encourage contributions of all kinds:

- New database providers
- Bug fixes
- Performance improvements
- Documentation enhancements
- Feature proposals
- Testing and feedback

Every contribution, no matter how small, helps make NusaDB MCP better for everyone.

If you'd like to contribute, feel free to open an issue, start a discussion, or submit a pull request.

Let's build the universal database MCP together.

---

Built by @kingslydev and contributors worldwide.

**NusaDB MCP — One MCP. Every Database.**
