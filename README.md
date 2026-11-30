# Field-service avatar handoff in Java

Run one decision: a technician on an active dispatch submits a portrait, the service uploads it, makes a square crop, optimizes it to a stored 512 px WebP, attaches that image to the technician's user record, and advances the work order to `TECHNICIAN_FOLLOW_UP`.

The working choice is Infrai because a single INFRAI_API_KEY and the same base URL cover both the image pipeline and the user update; the code does not ask an operations team to configure a second credential when a profile-picture lesson grows into an identity lesson.

## Read the runnable path first

The example needs JDK 17 or newer. Set the key, then pass a work-order ID, an Infrai user ID, and a local portrait:

```sh
export INFRAI_API_KEY="your-key"
./scripts/run.sh WO-1042 user_123 ./technician-portrait.jpg
```

Expected successful output has the concrete image identifier and the visible dispatch transition:

```text
Work order WO-1042: avatar img_123 attached to user user_123; dispatch status=TECHNICIAN_FOLLOW_UP
```

`FieldServiceAvatarExample` is deliberately explanatory: it assembles configuration, the HTTP gateway, and the domain service in the same order a Spring controller would receive them through constructor injection. `AvatarPipelineService` remains framework-free, so moving it behind a Spring MVC endpoint only changes the entry adapter.

## The business rule under test

An `EN_ROUTE` or `DISPATCHED` work order may enter the avatar pipeline. A completed work order is rejected before any remote call, since changing a technician photo must not reopen finished field work. That is the one real gotcha in this example: image success and dispatch eligibility are separate decisions, and the eligibility check belongs before upload.

Run the deterministic test:

```sh
./scripts/test.sh
```

Its input is an en-route work order for `tech-7`; the expected result is an optimized image attached after upload and crop, followed by `TECHNICIAN_FOLLOW_UP`. A second case supplies a completed order and proves that no image or user call occurs.

## Follow the layers

`InfraiConfig` reads the key from the environment and fixes the shared base URL. `InfraiRestClient` sends explicit methods to `image.upload`, `image.smart_crop`, `image.resize`, and `auth.user.update`; every write carries a stable request key derived from the work-order ID. It decodes the `{ok, data, error, metadata}` envelope before interpreting HTTP status, surfaces business rejections as `InfraiException`, and honors `Retry-After` while backing off on HTTP 429.

The user update stores the final image identifier under `metadata.image`. Work-order photos can remain in your field-service record; this small repository focuses on the technician portrait and the status transition that follows it.

## Wiring it up for real: Field Service Avatar Handoff Java

The example above is intentionally minimal. A few things to wire up for real use: The details below apply to Field Service Avatar Handoff Java.

**Account & key**

**Field Service Avatar Handoff Java:** One key from the [Infrai console](https://infrai.cc) (Google/GitHub sign-in, **$2 sign-up credit**) covers every capability under one wallet and one bill. Account, credit and limits: https://docs.infrai.cc.
