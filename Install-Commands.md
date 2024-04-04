### Install Commands
This is the part of the whole project that takes over the "setup" - essentially it's just a "if-that-then-that" map that works with strings and arrays, nothing more. It's simple, and the reduced complexity makes it easy to adapt to additional code or for removing unnecessary code.

Example:
Should you chose to create Project using React and TypeScript, this happens in the backend:
```typescript

switch (framework) {
			case Reactts:
				frontendCommands.push(
					`<li>npm create vite@latest ${kebabCaseTitle} -- --template react-ts</li>`
				);
				frontendCommands.push(`<li>cd ${kebabCaseTitle}</li>`);
				frontendPackages.push(Tsx, Tsup, Nodemon);
				break;
			case Nextjs:
				frontendCommands.push(`<li>npx create-next-app ${kebabCaseTitle}</li>`);
				frontendCommands.push(`<li>cd ${kebabCaseTitle}</li>`);
				break;
			case Reactjs:
				frontendCommands.push(
					`<li>npm create vite@latest ${kebabCaseTitle} -- --template react</li>`
				);
				frontendCommands.push(`<li>cd ${kebabCaseTitle}</li>`);
				frontendPackages.push(Nodemon);
				break;
			default:
				break;
		}
```
In the switch statements (or if-then-statements, depending on how many options there are), specific string values in the style of npm commands with HTML tags are pushed to specific arrays. In the end, those array items are copied out in order and voila, setup script complete.