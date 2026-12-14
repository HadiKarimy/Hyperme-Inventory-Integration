
# Hyperme Inventory Integration

## Introduction

Hyperme Inventory Integration is a WordPress
plugin designed to synchronize product information
between Hyperme online store and Sabzafzar
central inventory software.

## Main Features

- Retrieve product information from Sabzafzar API
- Synchronize product names and SKUs
- Update regular and sale prices
- Update product stock quantities
- Manual synchronization
- Scheduled synchronization
- Admin dashboard
- Synchronization logs
- Error handling

## Technologies

- PHP
- WordPress
- WooCommerce
- MySQL
- WP-Cron
- Git

## Architecture

The project follows a Layered Architecture
with Controller, Service, Repository and
Integration layers.

## Integration Mode

The current academic version uses a
simulated Sabzafzar API.

## Installation

1. Copy the plugin folder into:

   wp-content/plugins/

2. Activate the plugin from WordPress Admin.

3. Ensure WooCommerce is installed and active.

4. Open the plugin dashboard.

## Project Structure

- Controllers
- Services
- Repositories
- Integrations
- Models
- Scheduler
- Admin

## Future Improvements

- Real Sabzafzar API integration
- Advanced synchronization reports
- Support for variable products
- Improved error monitoring

## License

Academic Software Engineering Project.
