1) SHA (Secure Hash Algorithm):
•	Encode the Text
•	Converts the input string to UTF-8 bytes, which ensures proper handling of characters like Greek letters.
•	Create SHA-256 Hash Object
•	Uses Python’s hashlib.sha256() to initialize the hashing process.
•	Update Hash and Get Digest
•	sha256_hash.update(encoded_text) processes the encoded text.
•	hexdigest() returns the hash in hexadecimal format.
•	Example
•	Input: "Γεια σας κόσμε!" (“Hello world!” in Greek)
•	Output: SHA-256 hash string representing the message.



2) Elliptic Curve Cryptography (ECC):
•	Select an Elliptic Curve
•	Uses brainpoolP256r1 from tinyec registry for ECDH calculations.
•	Generate Private & Public Keys
•	Ka and Kb are secret keys for users A and B.
•	X = Ka * G and Y = Kb * G are the corresponding public keys.
•	Public keys can be shared over an insecure channel.
•	Compress Public Keys
•	compress() function reduces the public key representation to save space.
•	Compute Shared Secret
•	User A computes A_SharedKey = Ka * Y.
•	User B computes B_SharedKey = Kb * X.
•	Both shared keys are identical, demonstrating secure key exchange.
•	Verify
•	Prints both shared keys and confirms they are equal.


