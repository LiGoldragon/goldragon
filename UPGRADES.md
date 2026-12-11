# Code replica-only synchronization

Every authored user gains the final synchronization vector. li declares only Code, master ouranos and replica prometheus. No user key, account policy, capability, node fact, or Home presence changes. The replica authorizes the existing master identity and receives only a configurable system Unison program; no li Home is selected there. Legacy Synchronizer stays pinned and outside this rollout.

# Upgrades

## Horizon 0.27.1: known processor families

The pinned hardware library names the AMD processor in the EVO-X2, the
Rockchip processor in the Rock64 and the Broadcom processor in the Pi 3B.
A contradictory processor declaration is now rejected; generic x86-64
still makes no vendor claim. No goldragon machine declaration changes.

## Horizon 0.27: installed parts belong to the computer

Only ouranos declares the AX211 Bluetooth part for which its previous metal
configuration enabled Linux firmware. No other computer inherits that part
from a model. None of the ten machines supplies a separate processor-family
override; known model identities retain their processor, and an anonymous
installer does not guess one from its architecture. The declared resume
target and offset are unchanged. Only use the completed 0.27 producer and
matching Lojix reader; neither hardware preview is a deployment step.

## Horizon 0.26: per-computer parts

Each of the eight cluster computers and both generic installers declares an
empty additional-parts vector. Model catalogue parts still apply. An empty
vector is not evidence for or against an attached capture device. Only
ouranos retains its declared resume target and swap-file offset (139919360).

This definition requires the 0.26 hardware library and composer together with
the reader that carries them. The preceding 0.25 branch was never deployed.
Do not submit this definition to a 0.24 reader or merge it at h19y.

## Battery care on the three ThinkPads

ouranos, tiger and zeus declare `BatteryCare.{ 75 80 30 }`: charging resumes
below 75%, stops at 80%, and runs to full every 30 days, the values he let
land on 13 November, kept until he names others. They replace battery-ctl's
model-driven 75-80% window, which CriomOS's battery-care service retires.

A Lojix carrying Horizon 0.19.0 (0.10.11) cannot read this definition. It
lands on goldragon main only at h19y step 7, after production runs Lojix
0.26 and before CriomOS's battery-care branch merges.

## Horizon 0.23.2: the pin moves, the data does not

Goldragon composes with Horizon 0.23.2 (`334a4ee`). Horizon now builds on
build-base and takes no nixpkgs input, so the flake no longer passes it one.

The definition is unchanged, and composes byte for byte as it did under
0.19.0, so a Lojix carrying Horizon 0.19.0 still reads it. Composition now
refuses a node that declares MediaCenter twice. A definition that uses a
variant added since 0.19.0 (Headroom, MemoryCeiling, BatteryCare,
MediaCenter, NexusDevelopment) is submitted only once the running Lojix and
its Signal contracts carry Horizon 0.23.1 or later: Lojix 0.26.1 or later.

## Horizon 0.16.0: the OpenCode testing owner, StableCodex

Goldragon composes with Horizon 0.16.0.

- Ouranos names the owner of its OpenCode testing server:
  `OpenCodeTesting.li`, where it was `OpenCodeTesting.{}`.
- Bird's keys at tiger and zeus carry `StableCodex`: her Home keeps the
  stable core Codex and its own account data, a choice CriomOS-home used to
  make from the name bird.

The running Lojix and its Signal contracts must carry Horizon 0.16.0 before
this definition is submitted.

## Horizon 0.13.0: tailnet, router country, USB downlink

Goldragon composes with Horizon 0.13.0.

- Every tailnet client names its own reusable Headscale preauth-key secret:
  `TailnetClient.{ tailnetPreauthKeyOuranos }`, and likewise
  `tailnetPreauthKeyPrometheus`, `tailnetPreauthKeyMirrorAlpha`,
  `tailnetPreauthKeyMirrorBeta` and `tailnetPreauthKeyVmTesting`. Each
  `secrets/<name>.sops` is encrypted to that host's age key alone.
- The controller (ouranos) names its TLS secrets and carries the public
  cluster CA as base64 DER:
  `TailnetController.{ Some.MII… { headscaleTlsCertificate } { headscaleTlsKey } }`.
  It is `None` until the CA is minted; CriomOS refuses to evaluate a tailnet
  node while it is `None`.
- Prometheus's router declares its regulatory country, `MX`, as the last
  `RouterInterfaces` field.
- Ouranos declares `UsbDownlink.{ 10.44.0.0/24 }`. Prometheus declares none:
  its Router LAN already is `10.18.0.0/24`.

- Prometheus builds with eight jobs (`NixBuilder.Some.8`) and records its
  real 16 cores. Ouranos leaves the builder set: with no `NixBuilder`
  capability it projects `max-jobs = 0`, and its dispatcher list names
  Prometheus alone.

The running Lojix and its Signal contracts must carry Horizon 0.13.0 before
this definition is submitted.

## Fixed node location

Horizon 0.9 adds a trailing optional fixed location to every `NodeDefinition`.
Each existing node must carry `None`; a deliberately declared node location is
`Some.{ <latitude-degrees> <longitude-degrees> <altitude-metres> <accuracy-metres> }`.
The Ouranos value is a San Cristóbal de las Casas city-centre override supplied
by its user. It is not a laptop position measurement. Consumers must compose
this cluster source with the same pinned Horizon revision before materializing
or deploying a Horizon definition.

## HorizonDefinition composition

The retired `proposal.datom` (`Text<ClusterProposal>`) is replaced by
`cluster-definition.datom`, composed with the independently authored
`HorizonConfiguration` through Horizon’s typed composer. Consumers receive
only the canonical child
`<horizon-definition-derivation>/horizon-definition.datom`; they must not
infer sibling files or read this checkout.

Goldragon now exposes the composition directly as
`packages.<system>.horizon-definition`. The external configuration input is
pinned in `flake.lock`, so rebuilding keeps configuration, cluster data, and
Horizon producer provenance together.

## Synchronizer

`synchronizer.datomic` is now current canonical Datom and uses:

```protos
ClusterRole.{ NixBuilder HorizonDefinition.<canonical-absolute-child> }
```

This retires the temporary `DirectHost.prometheus` configuration while keeping
the prior outcome through typed dynamic selection: the current public
definition resolves `ouranos` at capacity one and `prometheus` at capacity
six, selecting `prometheus`. The remaining configuration semantics—forge,
checkout root, components, branch scheme, verify policy, and commit
identity—are unchanged.

Build `.#synchronizer-configuration` with the matching public Horizon
artifact, then decode it through Synchronizer `0.4.0`'s `validate` example as
shown in the README. This is generation and validation only; it never starts a
Synchronizer run or activates a service.
