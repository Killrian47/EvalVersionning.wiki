# Nomenclature rules

## Workflow

Our team has adopted a branch-based workflow, where each new feature or fix is developed in a dedicated branch. Once the task is complete, a Pull Request is opened to merge the branch into the main branch, ensuring seamless integration and the ability to review changes before merging. This workflow enables efficient management of different functionalities in simultaneous development, while maintaining a clean and organized code history structure.

Translated with www.DeepL.com/Translator (free version) 
## Branches
 
- Use explicit, descriptive branch names.
- For features, use the format: `feature/feature-name`.
- For corrections, use the format: `fix/correction-name`.
- Avoid vague or generic branch names.
 
Example:
``bash
git checkout -b feature/new-feature


# Commits Nomenclature Rules
 
## Commits
 
- Keep commits short, representing a single logical change.
- Use clear, concise commit messages, beginning with a capital letter.
- Use the present tense in the commit message.
 
Example:
bash
git commit -m "Adds feature X"

