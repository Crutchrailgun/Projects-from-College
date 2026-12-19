for list in fasttrack.txt sqlmap.txt john.lst; do
    for item in "sha1.txt:Raw-SHA1" \
                "sha256.txt:Raw-SHA256" \
                "sha512.txt:Raw-SHA512"; do
        file="${item%%:*}"
        format="${item##*:}"

        john --format="$format" \
             --wordlist="$list" "$file"
    done
done