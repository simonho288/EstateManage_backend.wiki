# EstateManage.Net Wiki

## History

The idea came from an estate committee chairman in Hong Kong in 2020. He felt the estate manager's daily works are tedious and clumsy. He thought it should be automated. And all tenants have their own mobile phones. Much paperwork could be eliminated. As he discussed with this repo maintainer [Simon Ho](https://github.com/simonho288) the requirements, feasibility, costs, and schedule to develop this kind of project. Simon Ho has over 40 years of software development experience and just retired and moved to the beautiful city of Vancouver Canada. The project has been highly confidently fulfilled. So they decided to make it happens. After one year of hard work, the system launched in 2021 in Hong Kong. It gained lots of client attraction and requested to add more features. Unfortunately, at the beginning of 2022 Hong Kong has a serious COVID-19 disaster. Over ten thousand seniors died including Simon's father. So the project was suspended and held for several months.

On May 2022, [Cloudflare announced D1](https://blog.cloudflare.com/introducing-d1/). Simon thought it's very awesome and excited to experiment with it. It's really really cool edge technology after carefully testing. Simon decided to re-write the EstateManage.Net in Cloudflare Workers with D1 as the database. The system is targeted to launch in 2023 spring.

## Introduce EstateManage.Net

EstateManage.net is a cloud-based platform that helps estate managers streamline their daily workloads and better serve their tenants. With EstateManage.net, estate managers can publish notices and automatically notify tenants through a mobile app, allowing for more efficient communication. Tenants can also use the mobile app to make amenity bookings and view promotions and ads from nearby shops.

EstateManage.net is designed to make life easier for both estate managers and tenants. It helps estate managers save time and reduce their workload, while also providing tenants with a convenient way to access important information and services. Whether you are an estate manager looking to streamline your operations or a tenant looking for a more efficient way to communicate with your estate manager, EstateManage.net has something to offer.

## Features

1. Tenant Mobile App (available in another repo)

- Tenant registration is easy just scan the registration QR-code.
- Supported tenant types: Residence, car park, shop, owner, tenant, occupant, agent.
- Publish notices for specific tenant types.
- Book an amenity. Tenant can select the time slot and day.
- Estate manage can gather promotions and publish for specific tenant types. e.g. Special discount from nearest grocery store.

2. EstateManage.net Admin Web

- Email and password login on desktop browser.
- Quickly setup the estate units (residences, carparks, shops) by copy & paste from spreadsheet.
- Upload the notices (PDF file) and specify the target audiences (residences, carparks, shops, tenants, owners, occupants, agents)
- Freely to define the estate amenities. Upload the amenity image. Setup the booking specification. Time slots, booking fees...
- Add marketplace feeds and specify the issue date. Upload the promotion ads (JPG file) and input the hyperlink to the vendor.

## Requirements

- Tenant Mobile App available for Android 8+ and iOS 12+
- Tenant Mobile App requires Internet connection which is 3G or above.
- Tenant Mobile App requires 5" or more screen size.
- EstateManage.Net admin web supports recent version of popular browsers: Chrome, Edge, Firefox, Safari.
- EstateManage.Net admin web requires desktop PC at least 1280 x 720 or more pixel screen size.

## Usage

_(Estate manager manual available soon on this Wiki)_

## Operating Philosophy

EstateManage.Net development keep in mind:

- 100% open sources. Published on GitHub.
- Faster performance. Runs on serverless edge over 275 data centers worldwide.
- Protect privacy and security in mind. Various encryption for data transmission, separated backend and frontend API access Keys.
- Easy to use. Whether self-hosted or well established platform.
- If the estate managers have technical background, they can fork the repo, follow the README instructions. Then finally runs on their own Cloudflare Workers.
- EstateManage.Net also has ready to use platform for non-technical estate managers. It's free to use without subscription fee. They just register with email and password, read the manual (available soon) then use it immediately.

## Troubleshooting

We know, as an estate manager, the stability platform is most important concern. We are not only develop the system with well organized testings (finish later), but also develop several monitoring programs to inspect the platform is running normally (finish later).

If the users face the problem, they can post it on [GitHub Discussions](https://github.com/simonho288/EstateManage_Backend/discussions). They can also directly email to the maintainer if they are [sponsor to this repo](https://github.com/sponsors/simonho288)

