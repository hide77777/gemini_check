#!/bin/bash

# --- 設定 ---
URL="https://gemini.google.com"
REGION_MARKER=',2,1,200,"'
BLOCKED_CODES=("CHN" "RUS" "BLR" "CUB" "IRN" "PRK" "SYR" "HKG" "MAC")

country_code_to_emoji() {
    echo "" 
}

get_local_date_string() {
    date "+%Y-%m-%d %H:%M:%S"
}

contains_element() {
    local e match="$1"
    shift
    for e; do [[ "$e" == "$match" ]] && return 0; done
    return 1
}

check_gemini() {
    local check_time=$(get_local_date_string)
    
    # ページを取得
    local body=$(curl -sL "$URL")
    
    if [ -z "$body" ]; then
        echo "Name: Gemini | Status: Failed | Region: N/A | Time: $check_time"
        return
    fi

    # 国コードの抽出 (macOSのgrep互換性を考慮)
    local country_code=$(echo "$body" | grep -oE "$REGION_MARKER[A-Z]{3}" | sed "s/$REGION_MARKER//")

    if [ -n "$country_code" ]; then
        local status="Yes"
        if contains_element "$country_code" "${BLOCKED_CODES[@]}"; then
            status="No"
        fi
        
        local emoji=$(country_code_to_emoji "$country_code")
        echo "Name: Gemini | Status: $status | Region: ${emoji}${country_code} | Time: $check_time"
    else
        echo "Name: Gemini | Status: Failed | Region: Unknown | Time: $check_time"
    fi
}

check_gemini
