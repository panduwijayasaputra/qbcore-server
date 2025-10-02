# FiveM QBCore Server

This repository contains the configuration and resources for a FiveM server using the QBCore framework.

## Structure

- `server.cfg` - Main server configuration.
- `cache/` - Server cache and temporary files.
- `resources/` - All server resources.
  - `[qb]/` - QBCore resources (core, jobs, inventory, etc.).
  - `[standalone]/` - Standalone resources.
  - `[cfx-default]/` - Default Cfx resources.
  - `[voice]/` - Voice resources.

## Getting Started

1. **Clone the repository** and place it in your FiveM server data directory.
2. **Install dependencies** for any resources that require them (see their individual README files).
3. **Configure your server** by editing `server.cfg`.
4. **Start the server** using your preferred method.

## QBCore

QBCore is a popular framework for FiveM servers, providing core functionality, jobs, inventory, and more.

- Core resource: [`qb-core`](resources/[qb]/qb-core)
- Example job: [`qb-policejob`](resources/[qb]/qb-policejob)
- Inventory system: [`qb-inventory`](resources/[qb]/qb-inventory)

## Useful Links

- [QBCore Documentation](https://docs.qbcore.org/)
- [FiveM Documentation](https://docs.fivem.net/)

## Contributing

Feel free to fork and submit pull requests for improvements or fixes.

## License

See individual resource folders for their respective licenses.