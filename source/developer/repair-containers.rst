Repairing container images and manifests
========================================

If CI stops after publishing a Conda package, its container image may be
missing from Quay. If CI stops after staging the image, the public tag may
still be missing. Use ``bioconda-utils repair-containers`` to recover either
case from Bioconda repodata and Quay. You can run it without the original
CI artifacts or a checkout of bioconda-recipes.

Recover a package from a laptop
-------------------------------

Suppose CI stopped after uploading MultiQC. With Docker and bioconda-utils
installed, preview the repairs for builds published in the last 24 hours.
Use ``--refresh-repodata`` to include packages published since the last
cache refresh.

.. code-block:: bash

   bioconda-utils repair-containers --package multiqc --since 24h --refresh-repodata --dry-run

Review the plan before publishing. Writes require Quay write access.
Set ``QUAY_LOGIN`` or ``QUAY_OAUTH_TOKEN``, or add ``--use-existing-auth``
to use an existing registry login.

If all images were staged and only the manifest job failed, publish the
tags without building images.

.. code-block:: bash

   bioconda-utils repair-containers --package multiqc --since 24h --manifests-only

If images are missing, run the full repair on a machine suitable for
executing package tests.

.. code-block:: bash

   bioconda-utils repair-containers --package multiqc --since 24h

The command reuses existing images. For missing images, it verifies the
downloaded Conda package against its SHA-256 hash and uses the embedded
recipe to build and test the image before uploading it. It then updates
both exact build tags (such as ``<name>:<version>--<build>``) and shared
multi-architecture tags (such as ``<name>:<version>``).

By default, the command repairs all eligible platforms. Configure Docker
with emulation such as QEMU to build for both amd64 and arm64 on one
machine. To repair only arm64, add ``--platform linux-aarch64``. Repeat
``--platform`` to select several platforms. Existing manifest entries for
unselected platforms are preserved.

Split builds across CI runners
------------------------------

Run the two staging jobs in parallel on their respective Linux runners
to avoid emulation. These commands omit ``--package``, so they cover all
eligible packages from the last seven days, the default window. Repeat
``--package`` in each job to limit repairs to specific packages.

.. code-block:: bash

   # On the amd64 runner
   bioconda-utils repair-containers --images-only --platform linux-64 --since 7d

   # On the arm64 runner
   bioconda-utils repair-containers --images-only --platform linux-aarch64 --since 7d

After both uploads succeed, run a single manifest job on either runner
so that only one job writes the shared tags.

.. code-block:: bash

   bioconda-utils repair-containers --manifests-only --since 7d

How repair selects builds
-------------------------

The time window applies to Conda package timestamps. When updating a
shared tag, repair considers existing images outside the window too.
It selects the highest build number for each platform and variant.

If the selection is ambiguous, a required image is missing, or an
existing shared digest cannot be identified, repair reports the failure
and preserves unknown digests. It continues processing independent groups
and exits with a nonzero status. Check which tags succeeded before retrying.
