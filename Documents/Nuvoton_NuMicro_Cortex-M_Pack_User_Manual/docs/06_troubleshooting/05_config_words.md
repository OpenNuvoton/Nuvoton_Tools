## CONFIG Words

This section covers errors when reading or programming User Configuration (CONFIG) words.

### CONFIG Read or Program Fails

If reading or programming CONFIG words fails in the **Configure CONFIG Words** dialog, check the following:

- Stop the debug session first.
- The **Chip series** must match the **Detected device**.
- If **Disable ICE Function**, **Security Lock** or **Advance Security Lock** was programmed, use **Chip Erase**
  in the NuMicro ICP Programming Tool.
