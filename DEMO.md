# Seuil demo

Requires a ZYQ interpreter built from https://github.com/Ruraam/Zyq (main).

Run the full qualification suite in a clean directory:

    cat seuil.zyq test_seuil.zyq > combined.zyq
    zyq --allow args,fs.read,fs.write,fs.atomic_write combined.zyq

Expected: 112 lines, exit 0.

Drive a real operation, one process per step, with a file proof:

    H=$(sha256sum seuil.zyq | cut -d' ' -f1)
    P="[{\"id\":\"seuil-source\",\"kind\":\"file_sha256\",\"path\":\"seuil.zyq\",\"expected\":\"$H\"}]"
    zyq --allow args,fs.read,fs.atomic_write seuil.zyq create-v03 operation.journal demo atomic-demo "$P"
    zyq --allow args,fs.read,fs.atomic_write seuil.zyq start-v03 operation.journal operator
    zyq --allow args,fs.read,fs.atomic_write seuil.zyq request-verification-v03 operation.journal operator
    zyq --allow args,fs.read,fs.atomic_write seuil.zyq complete-v03 operation.journal operator
    zyq --allow args,fs.read seuil.zyq brief operation.journal

Each publication reports `atomic_publication_verified`; the briefing shows recorded and current proof status separately, read-only.
