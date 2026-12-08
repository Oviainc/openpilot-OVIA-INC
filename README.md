# Ovia Inc: openpilot (fork of commaai/openpilot)

![Ovia Inc — openpilot body asset, the awake animation from the upstream selfdrive assets](openpilot/selfdrive/assets/body/awake.gif)

We maintain this fork of [commaai/openpilot](https://github.com/commaai/openpilot), an operating system for robotics that currently upgrades the driver assistance system on 300+ supported cars, as the upstream text below states. Upstream credit: commaai and contributors. Licence: MIT (see LICENSE).

**Our main site:** https://oviainc.github.io/ai-services/

**Upstream repository:** https://github.com/commaai/openpilot

## What this is

The robotics and driver assistance seat of the infrastructure and other group in our collection, and the most off-core seat in the collection, held as research rather than as a product line:

- The complete upstream project at the fork point: the openpilot system for supported cars, with its documentation, driving and safety related code, and community roadmap, as documented in the upstream text below.
- A driver assistance upgrade path for 300+ supported cars, installed through the comma hardware route described upstream, with a quick start, docs, roadmap, and contribution guides linked from the upstream header.
- A long running open robotics codebase: upstream opened on November 24, 2016, and carries about 64,270 stars at the time of this pass, with active development continuing upstream.

## Story

openpilot opened as a public project under commaai on November 24, 2016. The origin preserved in this repository is a robotics operating system applied first to cars: take the driver assistance system already present in supported vehicles and upgrade it through open software, developed in public with tests, a roadmap, and a community around the comma hardware.

We forked the project on August 24, 2026, at the August 21, 2026 snapshot (tip commit 084747c), into the infrastructure and other group of the Oviainc collection. In role, this fork is a research seat only: embodied systems that sense, decide, and act in the physical world, beside the virtual device seat (vphone-ws-ovia-inc) and the Android automation seat (artemis-ovia-inc), which act on devices rather than vehicles.

What we evaluate here is the research value of the stack, not a service offer:

- **System shape**: how a robotics operating system is organised when the output is a physical action: sensing, planning, control, and the boundaries between them.
- **Safety and testing discipline**: the upstream test and review culture around code that moves a vehicle, read as a standard for any embodied agent work.
- **Supported breadth against depth**: 300+ supported cars as a compatibility problem: what the project does to keep one codebase honest across that fleet.
- **Decision timing**: driving decisions under hard real time limits, read beside the decision model shelf (laya-ovia-inc, kev-ovia-inc), where the same timing question appears without the vehicle.

Where the project fits our work:

- **AI agents**: a direct fit only at the embodied end: agents that perceive and act in the physical world, with the vehicle as the clearest public example.
- **Context engineering**: a lighter fit: the driving scene as context, assembled from sensors in real time and discarded just as fast.
- **Business intelligence and data**: a lighter fit: fleet and driving data as an operational record, read for the shape of the data rather than for a dashboard offer.
- **Virtual production**: a light fit: simulation and captured driving material as reference for how real motion and real roads read on screen.

## Languages

Upstream ships no translated README editions in this repository, so the French and Spanish editions of the Ovia section follow here; the upstream body below stands in its original English.

### OVIA en français

OVIA est un studio et un laboratoire qui conçoit, construit et exploite des technologies pour tous, dans tous les domaines : des systèmes qui répondent, apprennent, créent, immergent, sécurisent et durent, le tout géré de bout en bout. openpilot figure sur l'étagère infrastructure de notre collection comme un siège de recherche en robotique et en aide à la conduite : un système d'exploitation ouvert qui améliore l'aide à la conduite de plus de 300 voitures prises en charge. Nous évaluons la forme du système, la discipline de sécurité et de test, ainsi que la prise de décision en temps réel, à titre de référence seulement.

### OVIA en español

OVIA es un estudio y un laboratorio que diseña, construye y opera tecnología para cualquier persona, en cualquier dominio: sistemas que responden, aprenden, crean, sumergen, aseguran y perduran, todo gestionado de principio a fin. openpilot está en el estante de infraestructura de nuestra colección como un puesto de investigación en robótica y asistencia al conductor: un sistema operativo abierto que mejora la asistencia al conductor en más de 300 coches compatibles. Evaluamos la forma del sistema, la disciplina de seguridad y de pruebas, y la toma de decisiones en tiempo real, solo como referencia.

## Modifications by Ovia Inc

Documentation only. Upstream code and content are unchanged from the fork point, except for documentation notes added in November 2026: a modification reference on November 4, 2026, replaced by this expanded treatment (Ovia section, story, language editions, and repository details) on November 30, 2026. Where a later commit in this repository says otherwise, that commit governs.

## Sync status

Stale, by the numbers of this pass. This fork carries the August 21, 2026 snapshot (tip commit 084747c) plus documentation commits of our own. A cross-repository compare at this pass records the fork as ahead by 1 documentation commit and behind by 507 commits, at merge base 084747c, with upstream still active on November 30, 2026. No sync was applied in this pass; a sync here is a deliberate decision for the collection owner, recorded as a recommendation in the rotation ledger.

## Related repositories

- [ai-services](https://github.com/Oviainc/ai-services): our flagship site: AI agents, machine learning in production, and AI products for business
- [artemis-ovia-inc](https://github.com/Oviainc/artemis-ovia-inc): the Android automation seat of the infrastructure shelf: natural language device action
- [vphone-ws-ovia-inc](https://github.com/Oviainc/vphone-ws-ovia-inc): the virtual device seat of the infrastructure shelf: virtual iPhones for research
- [laya-ovia-inc](https://github.com/Oviainc/laya-ovia-inc): the decision engine seat: typed decisions in a single forward pass

## Working with us

Start from our site: https://oviainc.github.io/ai-services/: the contact form there is the fastest way to reach us.

## Licence

MIT, as recorded in the LICENSE file in this fork and upstream. Upstream credit remains with commaai.

---

Ovia Inc: Artificial Intelligence and Context Engineering. Based in Canada, working wherever the work is.

---

<div align="center" style="text-align: center;">

<h1>openpilot</h1>

<p>
  <b>openpilot is an operating system for robotics.</b>
  <br>
  Currently, it upgrades the driver assistance system in 300+ supported cars.
</p>

<h3>
  <a href="https://docs.comma.ai">Docs</a>
  <span> · </span>
  <a href="https://docs.comma.ai/contributing/roadmap/">Roadmap</a>
  <span> · </span>
  <a href="https://github.com/commaai/openpilot/blob/master/docs/CONTRIBUTING.md">Contribute</a>
  <span> · </span>
  <a href="https://discord.comma.ai">Community</a>
  <span> · </span>
  <a href="https://comma.ai/shop">Try it on a comma four</a>
</h3>

Quick start: `bash <(curl -fsSL openpilot.comma.ai)`

[![openpilot tests](https://github.com/commaai/openpilot/actions/workflows/tests.yaml/badge.svg)](https://github.com/commaai/openpilot/actions/workflows/tests.yaml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![X Follow](https://img.shields.io/twitter/follow/comma_ai)](https://x.com/comma_ai)
[![Discord](https://img.shields.io/discord/469524606043160576)](https://discord.comma.ai)

</div>

<table>
  <tr>
    <td><a href="https://youtu.be/NmBfgOanCyk" title="Video By Greer Viau"><img src="https://github.com/commaai/openpilot/assets/8762862/2f7112ae-f748-4f39-b617-fabd689c3772"></a></td>
    <td><a href="https://youtu.be/VHKyqZ7t8Gw" title="Video By Logan LeGrand"><img src="https://github.com/commaai/openpilot/assets/8762862/92351544-2833-40d7-9e0b-7ef7ae37ec4c"></a></td>
    <td><a href="https://youtu.be/SUIZYzxtMQs" title="A drive to Taco Bell"><img src="https://github.com/commaai/openpilot/assets/8762862/05ceefc5-2628-439c-a9b2-89ce77dc6f63"></a></td>
  </tr>
</table>


Using openpilot in a car
------

To use openpilot in a car, you need four things:
1. **Supported Device:** a comma four, available at [comma.ai/shop/comma-four](https://www.comma.ai/shop/comma-four).
2. **Software:** The setup procedure for the comma four allows users to enter a URL for custom software. Use the URL `openpilot.comma.ai` to install the release version.
3. **Supported Car:** Ensure that you have one of [the 300+ supported cars](docs/CARS.md).
4. **Car Harness:** You will also need a [car harness](https://comma.ai/shop/car-harness) to connect your comma four to your car.

We have detailed instructions for [how to install the harness and device in a car](https://comma.ai/setup). Note that it's possible to run openpilot on [other hardware](https://blog.comma.ai/self-driving-car-for-free/), although it's not plug-and-play.


### Branches

Running `master` and other branches directly is supported, but it's recommended to run one of the following prebuilt branches:

| comma four branch      | comma 3X branch        | URL                                    | description                                                                         |
|------------------------|------------------------|----------------------------------------|-------------------------------------------------------------------------------------|
| `release-mici`         | `release-tizi`         | openpilot.comma.ai                     | This is openpilot's release branch.                                                 |
| `release-mici-staging` | `release-tizi-staging` | openpilot-test.comma.ai                | This is the staging branch for releases. Use it to get new releases slightly early. |
| `nightly`              | `nightly`              | openpilot-nightly.comma.ai             | This is the bleeding edge development branch. Do not expect this to be stable.      |
| `nightly-dev`          | `nightly-dev`          | installer.comma.ai/commaai/nightly-dev | Same as nightly, but includes experimental development features for some cars.      |

For [chestnut](https://comma.ai/shop/chestnut), use the following installer URLs:

| branch                       | URL                                                        | description                                                                         |
|------------------------------|------------------------------------------------------------|-------------------------------------------------------------------------------------|
| `release-chestnut`           | installer.comma.ai/commaai/release-chestnut                | This is openpilot's release branch.                                                 |
| `release-chestnut-staging`   | installer.comma.ai/commaai/release-chestnut-staging        | This is the staging branch for releases. Use it to get new releases slightly early. |
| `nightly-chestnut`           | installer.comma.ai/commaai/nightly-chestnut                | This is the bleeding edge development branch. Do not expect this to be stable.      |
| `nightly-chestnut-dev`       | installer.comma.ai/commaai/nightly-chestnut-dev            | Same as nightly, but includes experimental development features for some cars.      |

To start developing openpilot
------

openpilot is developed by [comma](https://comma.ai/) and by users like you. We welcome both pull requests and issues on [GitHub](http://github.com/commaai/openpilot).

* Join the [community Discord](https://discord.comma.ai)
* Check out [the contributing docs](docs/CONTRIBUTING.md)
* Check out the [openpilot tools](openpilot/tools/)
* Code documentation lives at https://docs.comma.ai
* Information about running openpilot lives on the [community wiki](https://github.com/commaai/openpilot/wiki)

Want to get paid to work on openpilot? [comma is hiring](https://comma.ai/jobs#open-positions) and offers lots of [bounties](https://comma.ai/bounties) for external contributors.

Safety and Testing
----

* openpilot observes [ISO26262](https://en.wikipedia.org/wiki/ISO_26262) guidelines, see [SAFETY.md](docs/SAFETY.md) for more details.
* openpilot has software-in-the-loop [tests](.github/workflows/tests.yaml) that run on every commit.
* The code enforcing the safety model lives in panda and is written in C, see [code rigor](https://github.com/commaai/panda#code-rigor) for more details.
* panda has software-in-the-loop [safety tests](https://github.com/commaai/panda/tree/master/tests/safety).
* Internally, we have a hardware-in-the-loop Jenkins test suite that builds and unit tests the various processes.
* panda has additional hardware-in-the-loop [tests](https://github.com/commaai/panda/blob/master/Jenkinsfile).
* We run the latest openpilot in a testing closet containing 10 comma devices continuously replaying routes.

<details>
<summary>MIT Licensed</summary>

openpilot is released under the MIT license. Some parts of the software are released under other licenses as specified.

Any user of this software shall indemnify and hold harmless Comma.ai, Inc. and its directors, officers, employees, agents, stockholders, affiliates, subcontractors and customers from and against all allegations, claims, actions, suits, demands, damages, liabilities, obligations, losses, settlements, judgments, costs and expenses (including without limitation attorneys’ fees and costs) which arise out of, relate to or result from any use of this software by user.

**THIS IS ALPHA QUALITY SOFTWARE FOR RESEARCH PURPOSES ONLY. THIS IS NOT A PRODUCT.
YOU ARE RESPONSIBLE FOR COMPLYING WITH LOCAL LAWS AND REGULATIONS.
NO WARRANTY EXPRESSED OR IMPLIED.**
</details>

<details>
<summary>User Data and comma Account</summary>

By default, openpilot uploads driving data to our servers. You can also access your data through [comma connect](https://connect.comma.ai/). We use your data to train better models and improve openpilot for everyone.

openpilot is open source software, and users can disable data collection if they wish.

openpilot logs the road-facing cameras, CAN, GPS, IMU, magnetometer, thermal sensors, crashes, and operating system logs.
The driver-facing camera and microphone are only logged if you explicitly opt-in in settings.

By using openpilot, you agree to [our Privacy Policy](https://comma.ai/privacy). You understand that use of this software or its related services will generate certain types of user data, which may be logged and stored at the sole discretion of comma. By accepting this agreement, you grant an irrevocable, perpetual, worldwide right to comma for the use of this data.
</details>
