# Exploring the CIA Triad

## Objective

Understand the **Confidentiality, Integrity and Availability (CIA)** principles using practical tasks on a Raspberry Pi.

---

# Part 1 – Confidentiality

1. Create a confidential file.

    ```bash
    nano secrets.txt
    ```

1. Write some confidential information.

1. Save the file.

1. Now restrict access:
    ```bash
    chmod 600 secrets.txt
    ```
1. Check permissions:
    ```bash
    ls -l secrets.txt
    ```

**Questions**
- Who can read this file?
  Answer: Only the file owner can read and write the file.
- How does file permission protect confidentiality?
  Answer: File permissions protect confidentially by restricting access to authorized users. This prevents unauthorized users from reading sensitive information. 
 
## Part 2 – Integrity

1. Create a hash of the file.
    ```bash
    sha256sum secrets.txt
    ```
    _What does "hash" do?

1. Save the output.

1. Modify the file.
    ```bash
    nano secrets.txt
    ```

1. Run the hash again.


** Questions**
- Did the hash change?
- Answer: Yes the hash changed because the file was modified.
- Why do security systems use hashing?
- Answer: Security systems use hashing to check if data has been changed and to make sure files have not been tampered with.


# Part 3 – Availability

1. Check system uptime:
    ```bash
    uptime
    ```

1. List running processes:
    ```bash
    top
    ```

**Questions**
- Why is system uptime important?
- Answer: System uptime is important because it shows that a computer system is working properly and is available when people need it. It helps prevent downtime and makes sure users can access services without problems.
- What happens if a system is unavailable?
- Answer: If a system is unavailable, users cannot access files, application or services. This can cause delays, loss of work, disruption to businesses and frustration for users.

## Deliverables
Include:
- Screenshot of file permissions
- Screenshot of hash results
- Answers to questions
- Reflection
    >Explain how this activity demonstrated the CIA triad.
