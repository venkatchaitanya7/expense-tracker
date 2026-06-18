# expense-tracker
from textual.app import App, ComposeResult
from textual.containers import Horizontal, Vertical
from textual.widgets import Header, Footer, Input, Button, DataTable

class ExpenseTrackerApp(App):
    """A modern, sleek terminal-based Expense Tracker."""
    
    # Custom CSS to make it look special (Dark mode theme with neon accents)
    CSS = """
    Screen {
        background: #1a1a1a;
    }
    #input-container {
        width: 100%;
        height: auto;
        margin: 1 0;
        align: center middle;
    }
    Input {
        width: 25;
        margin: 0 1;
        border: tall #3498db;
    }
    Button {
        background: #2ecc71;
        color: white;
        border: none;
        margin: 0 1;
    }
    Button:hover {
        background: #27ae60;
    }
    DataTable {
        height: 1fr;
        border: solid #34495e;
        margin: 1;
    }
    """

    BINDINGS = [("d", "toggle_dark", "Toggle dark mode"), ("q", "quit", "Quit")]

    def compose(self) -> ComposeResult:
        """Create child widgets for the app."""
        yield Header(show_clock=True)
        
        # Input row
        with Horizontal(id="input-container"):
            yield Input(placeholder="Item (e.g., Coffee)", id="item_input")
            yield Input(placeholder="Amount ($)", id="amount_input")
            yield Input(placeholder="Category (e.g., Food)", id="category_input")
            yield Button("Add Expense", id="add_btn")
            
        # Data table to display expenses
        yield DataTable()
        yield Footer()

    def on_mount(self) -> None:
        """Set up the table when the app starts."""
        table = self.query_one(DataTable)
        table.cursor_type = "row"
        table.add_columns("Item", "Amount ($)", "Category")

    def on_button_pressed(self, event: Button.Pressed) -> None:
        """Handle the add expense button click."""
        if event.button.id == "add_btn":
            item = self.query_one("#item_input", Input).value
            amount = self.query_one("#amount_input", Input).value
            category = self.query_one("#category_input", Input).value

            # Quick validation
            if item and amount and category:
                table = self.query_one(DataTable)
                # Add row to the beautifully styled table
                table.add_row(item, f"${amount}", category)
                
                # Clear inputs for next entry
                self.query_one("#item_input", Input).value = ""
                self.query_one("#amount_input", Input).value = ""
                self.query_one("#category_input", Input).value = ""
                
                # Focus back to the first input
                self.query_one("#item_input", Input).focus()

if __name__ == "__main__":
    app = ExpenseTrackerApp()
    app.run()
