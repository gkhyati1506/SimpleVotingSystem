# SimpleVotingSystem
The Simple Voting System allows multiple users to vote for predefined candidates such as Alice, Bob, and Carol. Each user can vote once, and the program counts and displays the total votes for each candidate along with the winner. It helps beginners practice input handling, loops, and condition statements in programming.

What is a Simple Voting System? A voting system allows multiple users to select their preferred candidate or option from a predefined list. The program records votes and displays results (vote counts) for each option.

Objective

1.Create a command-line tool to record user votes.

2.Maintain a count of votes for each candidate.

3.Display the results at the end.

    #!/bin/bash
    VOTE_FILE="votes.txt"
    if [ ! -f "$VOTE_FILE" ]; then
    echo "0 0 0" > "$VOTE_FILE"
    fi

    # ------------------------------------------
    # Show Menu with Description
    # ------------------------------------------
    show_menu() {
    echo ""
    echo "================================"
    echo "     SIMPLE VOTING SYSTEM"
    echo "================================"
    echo ""
    echo "Description:"
    echo "This simple voting system allows students to vote for a class representative."
    echo "You can vote for one of the three candidates: Alice, Bob, or Carol."
    echo "The votes are stored and counted in real time."
    echo ""
    echo "--------------------------------"
    echo "1. Vote for Class Representative"
    echo "2. View Results"
    echo "3. Exit"
    echo "--------------------------------"
    echo -n "Enter your choice: "
    }

    # ------------------------------------------
     # Voting Function
    # ------------------------------------------
    vote() {
    read alice bob carol < "$VOTE_FILE"
    
    echo ""
    echo "Vote for Class Representative:"
    echo "1) Alice"
    echo "2) Bob"
    echo "3) Carol"
    echo -n "Your choice: "
    read choice
    
    case $choice in
        1) ((alice++)); echo "You voted for Alice!" ;;
        2) ((bob++)); echo " You voted for Bob!" ;;
        3) ((carol++)); echo " You voted for Carol!" ;;
        *) echo " Invalid choice!" ; return ;;
    esac

    echo "$alice $bob $carol" > "$VOTE_FILE"
    }
    
    # ------------------------------------------
     # Show Results Function
    # ------------------------------------------
    show_results() {
    read alice bob carol < "$VOTE_FILE"
    total=$((alice + bob + carol))
    
    echo ""
    echo "================================"
    echo "        VOTING RESULTS"
    echo "================================"
    echo "Total Votes: $total"
    echo ""
    
    if [ "$total" -eq 0 ]; then
        echo "No votes yet! Please vote first."
        return
    fi
    
    alice_pct=$((alice * 100 / total))
    bob_pct=$((bob * 100 / total))
    carol_pct=$((carol * 100 / total))

    printf "Alice : %2d votes (%2d%%)\n" "$alice" "$alice_pct"
    printf "Bob   : %2d votes (%2d%%)\n" "$bob" "$bob_pct"
    printf "Carol : %2d votes (%2d%%)\n" "$carol" "$carol_pct"
    echo ""
    echo "---------- GRAPH ----------"
    
    draw_bar() {
        local pct=$1
        local bar=""
        for ((i=0; i<$pct/2; i++)); do
            bar+="█"
        done
        echo "$bar"
    }

    printf "Alice | %-50s %2d%%\n" "$(draw_bar "$alice_pct")" "$alice_pct"
    printf "Bob   | %-50s %2d%%\n" "$(draw_bar "$bob_pct")" "$bob_pct"
    printf "Carol | %-50s %2d%%\n" "$(draw_bar "$carol_pct")" "$carol_pct"
    
    echo "---------------------------"
    }
    
    # ------------------------------------------
     # Main Loop
    # ------------------------------------------
    while true; do
    show_menu
    read choice
    
    case $choice in
        1) vote ;;
        2) show_results ;;
        3) echo "Exiting... Thank you for voting! "; exit 0 ;;
        *) echo "Invalid option. Try again." ;;
    esac
    done
![WhatsApp Image 2025-11-05 at 22 12 50_0b08593a](https://github.com/user-attachments/assets/452faac7-ede9-4737-9bd7-45696a964223)
