# Crypter

This class can help you encrypt and decrypt string / files

Methods:
## encrypt
`encrypt(string $string, string $key)`
### params
**string** $string - string to be encrypted
**string** $key - key to string will be encrypted with. You will need it to decrypt encrypted string/file. If **key** is path to file and the file exists it will use content of it so you will need that file
### return
**string** encrypted string

## decrypt
`decrypt(string $string, string $key)`
### params
**string** $string - string to be encrypted
**string** $key - key to string will be encrypted with. You will need it to decrypt encrypted string/file. If key is path to file and the file exists it will use content of it so you will need that file
### return
**string** decrypted string

## encryptDirectory
`encryptDirectory(string $source, string $target, string $key)`
**string** $source source directory with files which will be encryptedd
**string** $target target directory where encrypted files will be saved
**string** $key - key to files will be encrypted with. You will need it to decrypt encrypted string/file. If key is path to file and the file exists it will use content of it so you will need that file
### return
**void**

## decryptDirectory
`decryptDirectory(string $source, string $target, string $key)`
**string** $source source directory with encrypted files
**string** $target target directory where decrypted files will be saved
**string** $key - key to files will be decrypted with. You will need it to decrypt encrypted string/file. If key is path to file and the file exists it will use content of it so you will need that file
### return
vo****id