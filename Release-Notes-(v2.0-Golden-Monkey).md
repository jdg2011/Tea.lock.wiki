Tea.lock’s seventh iteration has been nicknamed Golden Monkey, after the Chinese variety of black tea whose leaves resemble a monkey’s claw.

Development of Golden Monkey focused on security. They include the
following improvements listed below.

## Mathematically optimized hashing

The Golden Monkey keys hashes now use prime numbers in their functions, causing the task of
inverting key hashes extremely difficult, should someone attempt reverse-engineering a key.

## Extended keys
Keys in Golden Monkey have been extended from 10 to 12 characters to accommodate additional hashing. All hashing functions have been carefully refined to avoid key collisions (multiple keys decrypting the same ciphertext).

## Removal of special characters from output
Version 1.0 (Earl Grey) of Tea.lock introduced special characters that are uncommon to the English language in the encryption output. The purpose was to increase the confusion factor of the output and thereby deter adversaries.

Golden Monkey has removed these special characters, however, because they are not supported by all devices and applications. Furthermore, the confusion they added was cosmetic only; a skilled and determined adversary would not find them a serious obstacle.

## Notes
Note that ciphertext encrypted with previous versions of Tea.lock cannot be decrypted with Golden Monkey.