# GitHub Copilot Instructions for [SYR] Harvest Yield (Continued)

## Mod Overview and Purpose

**Mod Name**: [SYR] Harvest Yield (Continued)  
**Mod Description**: An update and continuation of the Syrchaliss mod, reworking plant harvest yield and animal gather yield mechanics in RimWorld. The mod allows for quick editing of yield-related stats and introduces a new system for yield values above 100%, enabling additional yield and preventing plant failure to be harvested at low stat values.

## Key Features and Systems

1. **Plant Harvest Yield**: 
   - Plants can fail to be harvested if the plant harvest yield stat is below 100%.
   - In versions 1.2 and below, any value above 100% has no impact.
   - In version 1.3, values above 100% provide additional yield.
   - This mod enables additional yield above 100% for versions 1.2 and below while changing how values below 100% work consistently in all versions.

2. **Animal Gather Yield**:
   - Animal gather yield mechanics are reworked similarly to plant harvest yield, ensuring consistency across versions.

3. **Mod Settings**:
   - Allows for quick editing of caps for all yield-related stats.
   - The max values for all yields, including butchery and mechanoid disassembly, can be adjusted in the mod settings.

## Coding Patterns and Conventions

- **Coding Standards**: Follow RimWorld's coding standards and conventions, ensuring readability and maintainability.
- **Modularity**: Keep the code modular and organized, with clear separation between different systems (e.g., plant yield, animal yield).
- **Comments and Documentation**: Use meaningful comments and documentation within the code to explain complex logic and system interactions.

## XML Integration

- **HarvestYieldXMLPatch.xml**: Contains XML patches for modifying existing RimWorld data.
- **About.xml**: Contains metadata about the mod, including dependencies.
- **ModSync.xml**: Used for mod synchronization and version control.

## Harmony Patching

- **HarmonyPatches.cs**: Contains Harmony patches for modifying existing game mechanics.
  - **ForceMilk**: Patches the milk gathering process.
  - **ForceWool**: Patches the wool gathering process.
  - **Transpiler**: Used for modifying the flow of existing methods to implement new yield mechanics.

## Suggestions for Copilot

1. **Code Snippets and Examples**:
   - Provide examples of how to create and apply Harmony patches.
   - Include snippets for XML patches and how to integrate them with the mod.

2. **Mod Settings UI**:
   - Show examples of how to create and manage mod settings within the RimWorld UI.
   - Include snippets for handling user input and updating settings.

3. **Error Handling and Logging**:
   - Provide examples of how to implement error handling and logging within the mod to ensure stability and ease of debugging.

4. **Integration with Other Mods**:
   - Include guidelines and examples on how to ensure compatibility with other mods, especially those that modify similar mechanics.

5. **Testing and Debugging**:
   - Provide tips and tools for testing and debugging Harmony patches and XML modifications.

## Conclusion

By following these instructions, developers can effectively utilize GitHub Copilot to enhance and maintain the [SYR] Harvest Yield (Continued) mod, ensuring consistent performance and user satisfaction.

## Project Solution Guidelines
- Relevant mod XML files are included as Solution Items under the solution folder named XML, these can be read and modified from within the solution.
- Use these in-solution XML files as the primary files for reference and modification.
- The `.github/copilot-instructions.md` file is included in the solution under the `.github` solution folder, so it should be read/modified from within the solution instead of using paths outside the solution. Update this file once only, as it and the parent-path solution reference point to the same file in this workspace.
- When making functional changes in this mod, ensure the documented features stay in sync with implementation; use the in-solution `.github` copy as the primary file.
- In the solution is also a project called Assembly-CSharp, containing a read-only version of the decompiled game source, for reference and debugging purposes.
- For any new documentation, update this copilot-instructions.md file rather than creating separate documentation files.


## Hard rules (must follow)
- Do NOT run commands that modify the repo (no git commit, git apply, dotnet format) unless explicitly asked.
- Prefer minimal reads: read only the smallest code region needed (around the suspicious lines).
- When mentioning SonarQube issues, automatically use the SonarQube MCP service to fetch and address issues instead of making inferred fixes without querying SonarQube first.
- When mentioning the rimworld log, automatically use the Rimworld MCP service to fetch the log.

