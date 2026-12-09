# EX-NO-13-MESSAGE-AUTHENTICATION-CODE-MAC
# Name: Bhuvaneshwaran TU
# Reg. No.: 212224040049
## AIM:
To implement MESSAGE AUTHENTICATION CODE(MAC)

## ALGORITHM:

1. Message Authentication Code (MAC) is a cryptographic technique used to verify the integrity and authenticity of a message by using a secret key.

2. Initialization:
   - Choose a cryptographic hash function \( H \) (e.g., SHA-256) and a secret key \( K \).
   - The message \( M \) to be authenticated is input along with the secret key \( K \).

3. MAC Generation:
   - Compute the MAC by applying the hash function to the combination of the message \( M \) and the secret key \( K \): 
     \[
     \text{MAC}(M, K) = H(K || M)
     \]
     where \( || \) denotes concatenation of \( K \) and \( M \).

4. Verification:
   - The recipient, who knows the secret key \( K \), computes the MAC using the received message \( M \) and the same hash function.
   - The recipient compares the computed MAC with the received MAC. If they match, the message is authentic and unchanged.

5. Security: The security of the MAC relies on the secret key \( K \) and the strength of the hash function \( H \), ensuring that an attacker cannot forge a valid MAC without knowledge of the key.

## Program:
```

#include <stdio.h>
#include <string.h>

int main()
{
    char message[100], key[100];
    unsigned int mac = 0, verify = 0;
    int i;

    printf("Enter the message: ");
    scanf(" %[^\n]", message);

    printf("Enter the secret key: ");
    scanf(" %[^\n]", key);
    for(i = 0; message[i] != '\0'; i++)
        mac = mac + message[i] * key[i % strlen(key)];

    printf("\nGenerated MAC: %u\n", mac);
    for(i = 0; message[i] != '\0'; i++)
        verify = verify + message[i] * key[i % strlen(key)];

    if(mac == verify)
        printf("MAC Verification Successful\n");
    else
        printf("MAC Verification Failed\n");

    return 0;
}

```


## Output:

<img width="1263" height="712" alt="image" src="https://github.com/user-attachments/assets/68ca6b5c-4922-4a1e-a2d6-99cb8fa48682" />


## Result:
The program is executed successfully.
